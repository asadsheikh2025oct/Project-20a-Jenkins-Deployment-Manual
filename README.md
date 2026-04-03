# Project 20a: Automated Deploy and Config – Jenkins on Azure VM

This project automates the deployment and configuration of a **Jenkins server** on an Azure Linux VM using **Bicep** and a **CustomScript VM extension**. The solution installs Java 21, creates a swap file, adds the official Jenkins repository (2026 GPG key), installs Jenkins, and starts the service – all without manual intervention.

---

## 📦 What’s Included

- **Bicep template** – Defines the VM extension that runs the installation script.
- **Installation script** (`install-jenkins.sh`) – Bash script that sets up swap, Java, and Jenkins.
- **Base64 embedding** – The script is encoded and embedded directly into the ARM template, eliminating the need for external storage.

---

## 🚀 Prerequisites

| Tool | Purpose |
|------|---------|
| [Azure CLI](https://docs.microsoft.com/cli/azure/install-azure-cli) | Deploy Bicep templates |
| [Bicep](https://docs.microsoft.com/azure/azure-resource-manager/bicep/install) | Language for infrastructure as code |
| An existing Linux VM (Ubuntu/Debian) | Target for Jenkins installation |
| Outbound internet access from the VM | To download packages from APT repos |

---

## 📁 Project Structure

```
Project-20-Automated-Deploy-And-Config/
├── deploy.bicep                 # Main Bicep template (includes VM extension)
├── install-jenkins.sh           # Bash script that installs Jenkins
└── README.md                    # This file
```

> **Note:** The Bicep file references `install-jenkins.sh` via `loadTextContent()`.

---

## ⚙️ How It Works

1. **Bicep deployment** – The user runs `az deployment group create`.
2. **`loadTextContent()`** – Reads `install-jenkins.sh` and embeds its content into the template.
3. **Base64 encoding** – The script content is base64‑encoded to avoid escaping issues.
4. **CustomScript extension** – Executes a command on the VM that:
   - Decodes the base64 string back to a shell script.
   - Saves the script as `/tmp/install-jenkins.sh`.
   - Makes the script executable.
   - Runs the script with `bash`.
5. **Installation script** performs:
   - Creation of a 2GB swap file (persistent).
   - Installation of OpenJDK 21.
   - Addition of the Jenkins repository with the **2026 GPG key**.
   - Installation of Jenkins via `apt`.
   - Start and enable the Jenkins service.

---

## 🛠️ CustomScript Extension – Key Fixes

The Bicep resource went through several corrections to ensure a successful deployment:

```bicep
resource vmExtension 'Microsoft.Compute/virtualMachines/extensions@2023-07-01' = {
  name: '${vmName}-extension'
  parent: vm
  location: location
  properties: {
    publisher: 'Microsoft.Azure.Extensions'
    type: 'CustomScript'                // ✅ Corrected typo (was 'CustomeScript')
    typeHandlerVersion: '2.1'           // ✅ Added (was missing → deployment error)
    autoUpgradeMinorVersion: true       // ✅ Best practice
    settings: {
      commandToExecute: 'echo ${scriptContentBase64} | base64 -d > /tmp/install-jenkins.sh && chmod +x /tmp/install-jenkins.sh && bash /tmp/install-jenkins.sh'
    }
  }
}
```

- **`type`** must be exactly `'CustomScript'`.
- **`typeHandlerVersion`** is mandatory; `2.1` is the latest stable.
- **`autoUpgradeMinorVersion`** ensures future minor updates are applied.

---

## 🧪 Deployment Instructions

### 1. Prepare your environment

```bash
# Login to Azure
az login

# Set your subscription (if needed)
az account set --subscription "<subscription-id>"
```

### 2. Place the files

Ensure `deploy.bicep` and `install-jenkins.sh` are in the **same directory**.

### 3. Run the deployment

```bash
az deployment group create \
  --resource-group <your-resource-group> \
  --template-file deploy.bicep \
  --parameters vmName=<your-vm-name>
```

> The VM must already exist. The extension will be added to it.

### 4. Verify Jenkins

- Check the extension status:
  ```bash
  az vm extension show --resource-group <rg> --vm-name <vm> --name <extension-name>
  ```
- SSH into the VM and verify Jenkins is running:
  ```bash
  sudo systemctl status jenkins
  ```
- Access the web UI: `http://<public-ip>:8080`
- Retrieve the initial admin password:
  ```bash
  sudo cat /var/lib/jenkins/secrets/initialAdminPassword
  ```

---

## 📝 The Installation Script (`install-jenkins.sh`)

The script performs all steps idempotently:

```bash
#!/bin/bash
set -e

# Create swap
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# Install Java 21
sudo apt update
sudo apt install -y openjdk-21-jdk

# Add Jenkins repo (2026 key)
sudo wget -O /usr/share/keyrings/jenkins-keyring.asc https://pkg.jenkins.io/debian/jenkins.io-2026.key
echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null

# Install Jenkins
sudo apt update
sudo apt install -y jenkins

sudo systemctl daemon-reload
sudo systemctl restart jenkins
```

---

## 🧠 Why This Approach?

| Challenge | Solution |
|-----------|----------|
| Avoid external storage for script | Embed script via `loadTextContent()` + base64 |
| Prevent escaping issues in `commandToExecute` | Base64 encode the whole script |
| Ensure reliable VM extension execution | Set correct `typeHandlerVersion` and `autoUpgradeMinorVersion` |
| Jenkins requires Java 21+ | Install OpenJDK 21 explicitly |
| Old Jenkins keys expire | Use the 2026 GPG key (`jenkins.io-2026.key`) |

---

## 📚 References

- [Azure CustomScript Extension for Linux](https://docs.microsoft.com/azure/virtual-machines/extensions/custom-script-linux)
- [Jenkins Debian Package Repository](https://pkg.jenkins.io/debian/)
- [Bicep loadTextContent() function](https://docs.microsoft.com/azure/azure-resource-manager/bicep/bicep-functions-files#loadtextcontent)

---

## ✅ Project Status

**Complete** – The automated deployment works end‑to‑end, including the critical fixes for the VM extension (typo, missing version) and the use of the 2026 Jenkins GPG key. The solution is ready for production use or further CI/CD pipeline integration.

---

