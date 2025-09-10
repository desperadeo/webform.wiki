Welcome to the webform wiki!

/etc/nginx/conf.d/webform.conf
```
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
    }
}
```

/etc/systemd/system/webform.service
```
[Unit]
Description=Flask App - VM Creation Form
After=network.target

[Service]
User=root
WorkingDirectory=/opt/webform
Environment="PATH=/opt/webform/venv/bin"
ExecStart=/opt/webform/pouet/bin/python3.13 app.py

Restart=always

[Install]
WantedBy=multi-user.target
```

app.py
```
from flask import Flask, render_template, request, redirect, url_for, flash
import json
import os
import requests
from requests.auth import HTTPBasicAuth
import subprocess
from pyVim.connect import SmartConnect, Disconnect
from pyVmomi import vim
import ssl
import platform
import subprocess


app = Flask(__name__)
app.secret_key = "supersecretkey"  # À sécuriser en production

# Dossier local où seront générés les fichiers tfvars
TFVARS_DIR = "./tfvars"
os.makedirs(TFVARS_DIR, exist_ok=True)

# Configuration Jenkins
JENKINS_SERVER = "<JENKINS_FQDN>"
JENKINS_URL = "http://<JENKINS_FQDN>:8080"
JENKINS_JOB = "terraform-deploy"
JENKINS_USER = "admin"  # 🔁 À remplacer
JENKINS_API_TOKEN = "<TOKEN>"  # 🔁 À remplacer
JENKINS_DESTINATION = f"/srv/terraform-tfvars/tfvars" #/var/lib/jenkins/terraform/tfvars"

#-------
def find_vm_recursively(entity, target_name):
    if isinstance(entity, vim.VirtualMachine):
        if entity.name.lower() == target_name.lower():
            return True
    elif hasattr(entity, 'childEntity'):
        for child in entity.childEntity:
            if find_vm_recursively(child, target_name):
                return True
    return False

def check_vm_exists(vm_name):
    context = ssl._create_unverified_context()
    si = SmartConnect(
        host="infra-vcsa1.lab-dcsr.unil.ch",
        user="administrator@vsphere.lab-dcsr",
        pwd="PouetPouet123!",
        sslContext=context
    )

    content = si.RetrieveContent()
    for datacenter in content.rootFolder.childEntity:
        if find_vm_recursively(datacenter.vmFolder, vm_name):
            Disconnect(si)
            return True
    Disconnect(si)
    return False

def is_ip_pingable(ip):
    param = "-n" if platform.system().lower() == "windows" else "-c"
    try:
        result = subprocess.run(["ping", param, "1", ip],
                                stdout=subprocess.DEVNULL,
                                stderr=subprocess.DEVNULL)
        return result.returncode == 0
    except Exception:
        return False

def check_ip_exists_in_vsphere(ip_to_check):
    context = ssl._create_unverified_context()
    si = SmartConnect(
        host="infra-vcsa1.lab-dcsr.unil.ch",
        user="administrator@vsphere.lab-dcsr",
        pwd="PouetPouet123!",
        sslContext=context
    )

    content = si.RetrieveContent()
    container = content.viewManager.CreateContainerView(
        content.rootFolder, [vim.VirtualMachine], True
    )
    for vm in container.view:
        try:
            if vm.guest and vm.guest.net:
                for net in vm.guest.net:
                    if hasattr(net, 'ipConfig') and net.ipConfig and net.ipConfig.ipAddress:
                        for addr in net.ipConfig.ipAddress:
                            if addr.ipAddress == ip_to_check:
                                Disconnect(si)
                                return True
                    elif net.ipAddress:  # fallback for older vSphere / tools
                        if ip_to_check in net.ipAddress:
                            Disconnect(si)
                            return True
        except Exception as e:
            continue

    Disconnect(si)
    return False
#-------

@app.route('/')
def index():
    return render_template('form.html')

@app.route('/check-vm', methods=['GET'])
def check_vm():
    hostname = request.args.get('hostname')
    if not hostname:
        return {"exists": False}, 400
    exists = check_vm_exists(hostname)
    return {"exists": exists}, 200

@app.route('/check-ip', methods=['GET'])
def check_ip():
    ip = request.args.get('ip')
    if not ip:
        return {"reachable": False}, 400
    reachable = is_ip_pingable(ip)
    return {"reachable": reachable}, 200

@app.route('/check-ip-vsphere', methods=['GET'])
def check_ip_vsphere():
    ip = request.args.get('ip')
    if not ip:
        return {"exists": False}, 400
    exists = check_ip_exists_in_vsphere(ip)
    return {"exists": exists}, 200

@app.route('/check-ip-all', methods=['GET'])
def check_ip_all():
    ip = request.args.get('ip')
    if not ip:
        return {"exists": False}, 400

    exists_vsphere = check_ip_exists_in_vsphere(ip)
    reachable = is_ip_pingable(ip)

    return {"exists_in_vsphere": exists_vsphere, "pingable": reachable}, 200

@app.route('/submit', methods=['POST'])
def submit():
    vm_name = request.form['hostname']
    ip = request.form['ip']
    cpu = int(request.form['cpu'])
    memory = int(request.form['memory'])
    os_type = request.form['os_type']
    additional_disk = request.form.get('additional_disk')
    custom_disk = request.form.get('custom_disk_size')

    # Construire la config de base
    vm_config = {
        "ip": ip,
        "hostname": vm_name,
        "cpu": cpu,
        "memory": memory,
        "os_type": os_type
    }

    # Gérer le disque additionnel
    if additional_disk:
        if additional_disk == "custom":
            try:
                custom_size = int(custom_disk)
                if custom_size > 500:
                    vm_config["additional_disk_gb"] = custom_size
                else:
                    flash("La taille personnalisée du disque doit être supérieure à 500 GB.")
                    return redirect(url_for('index'))
            except ValueError:
                flash("Valeur invalide pour le disque personnalisé.")
                return redirect(url_for('index'))
        else:
            vm_config["additional_disk_gb"] = int(additional_disk)

    # Génération du fichier tfvars
    tfvars_data = {
        "vms": {
            vm_name: vm_config
        }
    }

    file_path = os.path.join(TFVARS_DIR, f"{vm_name}.tfvars.json")
    with open(file_path, 'w') as f:
        json.dump(tfvars_data, f, indent=2)

    flash(f"Fichier tfvars généré : {file_path}")

    # Transfert SCP
    try:
        subprocess.run([
            "/usr/bin/scp", file_path,
            f"{JENKINS_USER}@10.128.14.196:{JENKINS_DESTINATION}/{vm_name}.tfvars.json"
        ], check=True)
        flash("Fichier copié sur le serveur Jenkins.")
    except subprocess.CalledProcessError as e:
        flash(f"Erreur lors du transfert SCP : {str(e)}")
        return redirect(url_for('index'))

    # Déclenchement du job Jenkins
    jenkins_api_url = f"{JENKINS_URL}/job/{JENKINS_JOB}/buildWithParameters"
    response = requests.post(
        jenkins_api_url,
        auth=HTTPBasicAuth(JENKINS_USER, JENKINS_API_TOKEN),
        params={"VM_NAME": vm_name}
    )

    if response.status_code in [200, 201]:
        flash("Job Jenkins déclenché avec succès.")
    else:
        flash(f"Erreur Jenkins : {response.status_code} - {response.text}")

    return redirect(url_for('index'))

if __name__ == '__main__':
    app.run(debug=True, host='0.0.0.0')
```

form.html
```
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Create a VM</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-100 text-gray-800 min-h-screen flex items-center justify-center p-4">

  <div class="w-full max-w-md bg-white shadow-lg rounded-xl p-6 space-y-6">
    <!-- UNIL Logo -->
    <div class="flex justify-center">
      <img src="static/Logo_UNIL.png" alt="UNIL Logo" class="h-10">
    </div>

    <h1 class="text-xl font-semibold text-center">VM Request Form</h1>

    <!-- Flask flash messages -->
    {% with messages = get_flashed_messages() %}
      {% if messages %}
        <ul class="text-red-500 text-sm">
          {% for message in messages %}
            <li><strong>{{ message }}</strong></li>
          {% endfor %}
        </ul>
      {% endif %}
    {% endwith %}

    <form method="POST" action="{{ url_for('submit') }}" class="space-y-4">
      <!-- Hostname -->
      <div>
        <label class="block text-sm font-medium">Hostname</label>
        <input type="text" name="hostname" required id="hostname"
          class="w-full px-4 py-2 border border-gray-300 rounded-lg bg-white text-gray-900 focus:outline-none focus:ring-2 focus:ring-blue-500 transition">
        <p id="hostname-error" class="text-red-500 text-sm mt-1 hidden">⚠️ This hostname already exists in vSphere.</p>
      </div>

      <!-- IP Address -->
      <div>
        <label class="block text-sm font-medium">IP Address</label>
        <input type="text" name="ip" required id="ip"
          class="w-full px-4 py-2 border border-gray-300 rounded-lg bg-white text-gray-900 focus:outline-none focus:ring-2 focus:ring-blue-500 transition">
        <p id="ip-error" class="text-red-500 text-sm mt-1 hidden">⚠️ This IP address is already in use.</p>
      </div>

      <!-- CPU -->
      <div>
        <label class="block text-sm font-medium">CPU</label>
        <select name="cpu" required
          class="w-full px-4 py-2 border border-gray-300 rounded-lg bg-white text-gray-900 focus:outline-none focus:ring-2 focus:ring-blue-500 transition">
          <option value="2">2</option>
          <option value="4">4</option>
          <option value="8">8</option>
          <option value="16">16</option>
        </select>
      </div>

      <!-- Memory -->
      <div>
        <label class="block text-sm font-medium">Memory (GB)</label>
        <select name="memory" required
          class="w-full px-4 py-2 border border-gray-300 rounded-lg bg-white text-gray-900 focus:outline-none focus:ring-2 focus:ring-blue-500 transition">
          <option value="4096">4</option>
          <option value="8192">8</option>
          <option value="16384">16</option>
          <option value="32768">32</option>
          <option value="65536">64</option>
        </select>
      </div>

      <!-- Additional Disk Size -->
      <div>
        <label class="block text-sm font-medium">Additional Disk (GB)</label>
        <select name="additional_disk" id="additional_disk"
          class="w-full px-4 py-2 border border-gray-300 rounded-lg bg-white text-gray-900 focus:outline-none focus:ring-2 focus:ring-blue-500 transition">
          <option value="">None</option>
          <option value="100">100</option>
          <option value="200">200</option>
          <option value="300">300</option>
          <option value="500">500</option>
          <option value="custom">Custom</option>
        </select>
      </div>

      <!-- Custom Disk Input -->
      <div id="custom-disk-container" class="hidden">
        <label class="block text-sm font-medium mt-2">Custom Disk Size (GB)</label>
        <input type="number" min="501" step="1" name="custom_disk_size" id="custom_disk_size"
          class="w-full px-4 py-2 border border-gray-300 rounded-lg bg-white text-gray-900 focus:outline-none focus:ring-2 focus:ring-blue-500 transition"
          placeholder="Enter size > 500">
      </div>

      <!-- OS Type -->
      <div>
        <label class="block text-sm font-medium">Operating System</label>
        <select name="os_type"
          class="w-full px-4 py-2 border border-gray-300 rounded-lg bg-white text-gray-900 focus:outline-none focus:ring-2 focus:ring-blue-500 transition">
          <option value="linux">Linux</option>
          <option value="windows">Windows</option>
        </select>
      </div>

      <!-- Submit -->
      <div>
        <input type="submit" value="Submit"
          class="w-full bg-blue-600 hover:bg-blue-700 text-white font-semibold py-2 px-4 rounded-lg transition transform hover:scale-[1.01]">
      </div>
    </form>
  </div>

<script>
document.addEventListener("DOMContentLoaded", function () {
  const form = document.querySelector("form");
  const hostnameInput = document.querySelector("#hostname");
  const hostnameError = document.querySelector("#hostname-error");
  const ipInput = document.querySelector("#ip");
  const ipError = document.getElementById("ip-error");

  let vmExists = false;
  let ipOccupied = false;

  // Check if hostname exists in vSphere
  hostnameInput.addEventListener("blur", function () {
    const hostname = this.value.trim();
    if (!hostname) return;

    fetch(`/check-vm?hostname=${hostname}`)
      .then(response => response.json())
      .then(data => {
        vmExists = data.exists;
        if (vmExists) {
          hostnameInput.classList.add("border-red-500");
          hostnameError.classList.remove("hidden");
        } else {
          hostnameInput.classList.remove("border-red-500");
          hostnameError.classList.add("hidden");
        }
      })
      .catch(err => {
        console.error("Hostname check failed:", err);
      });
  });

  // Check if IP exists in vSphere or is pingable
  ipInput.addEventListener("blur", function () {
    const ip = this.value.trim();
    if (!ip) return;

    fetch(`/check-ip-all?ip=${ip}`)
      .then(response => response.json())
      .then(data => {
        ipOccupied = data.exists_in_vsphere || data.pingable;
        if (ipOccupied) {
          ipInput.classList.add("border-red-500");
          ipError.classList.remove("hidden");
          ipError.innerText = "⚠️ This IP address is already in use (vSphere or pingable).";
        } else {
          ipInput.classList.remove("border-red-500");
          ipError.classList.add("hidden");
        }
      })
      .catch(err => {
        console.error("IP check failed:", err);
      });
  });

  // Prevent submission if there are validation errors
  form.addEventListener("submit", function (e) {
    if (vmExists || ipOccupied) {
      e.preventDefault();
      alert("Please fix the errors before submitting the form.");
    }
  });
});

  // Toggle custom disk input
  const diskSelect = document.getElementById("additional_disk");
  const customDiskContainer = document.getElementById("custom-disk-container");
  const customDiskInput = document.getElementById("custom_disk_size");

  diskSelect.addEventListener("change", function () {
    if (this.value === "custom") {
      customDiskContainer.classList.remove("hidden");
      customDiskInput.required = true;
    } else {
      customDiskContainer.classList.add("hidden");
      customDiskInput.required = false;
      customDiskInput.value = "";
    }
  });
</script>

</body>
</html>
```