# 🚀 Hybrid Dev Environment: WSL (Control Node) + VMware Ubuntu (Managed Node)

## 📌 Overview

This project demonstrates a **hybrid Linux development and management environment** using:

* **WSL (Windows Subsystem for Linux)** → Control Node
* **VMware Ubuntu 24.04 (VM2)** → Managed Node
* **VS Code Remote Development** → Coding interface

This setup simulates a **real-world DevOps / distributed system architecture**, where one system controls and manages another.

---

## 🧠 System Architecture

```text
+---------------------------+
|      Windows Host         |
|---------------------------|
| VS Code | File Explorer   |
+-------------+-------------+
              |
              v
+---------------------------+
|   WSL (Control Node)      |
|---------------------------|
| Bash | Python | SSH       |
| Automation / Scripts      |
+-------------+-------------+
              |
     (SSH Connection)
              |
              v
+---------------------------+
| VM2 (Managed Node)        |
| Ubuntu 24.04 (VMware)     |
|---------------------------|
| Services | Apps | Server  |
+---------------------------+
```

---

## 🧰 Technologies Used

* WSL (Control Node)
* VMware Workstation (VM Hosting)
* Ubuntu 24.04 (Managed Node - VM2)
* Visual Studio Code
* OpenSSH
* Python (Automation & scripting)

---

## 🎯 Objectives

* Build a **multi-node Linux environment**
* Practice **remote server management using SSH**
* Understand **control node ↔ managed node architecture**
* Enable **development + deployment workflow**

---

## ⚙️ Setup Instructions

---

### 🔹 Step 1: Setup WSL (Control Node)

```bash
wsl --install
```

After restart:

```bash
wsl
```

Update system:

```bash
sudo apt update && sudo apt upgrade -y
```

---

### 🔹 Step 2: Setup VMware (VM2 - Managed Node)

1. Install VMware Workstation
2. Create a new VM
3. Install **Ubuntu 24.04**
4. Configure:

   * Username & password
   * Network: **Bridged or NAT**

---

### 🔹 Step 3: Install SSH on Managed Node (VM2)

Inside VM2:

```bash
sudo apt update
sudo apt install openssh-server -y
```

Start SSH service:

```bash
sudo systemctl start ssh
sudo systemctl enable ssh
```

Check status:

```bash
sudo systemctl status ssh
```

---

### 🔹 Step 4: Find IP Address of VM2

```bash
ip a
```

Example:

```text
192.168.1.10
```

---

### 🔹 Step 5: Connect from WSL (Control Node)

From WSL:

```bash
ssh username@192.168.1.10
```

First-time connection:

```text
yes
```

Now your control node is connected to managed node ✅

---

## 🔗 VS Code Integration

### Open WSL in VS Code

```bash
code .
```

Install extension:

* Remote - WSL

---

### (Optional) Connect to VM via SSH in VS Code

Install extension:

* Remote - SSH

Add host:

```bash
ssh username@192.168.1.10
```

---

## 📁 File Access

### Access WSL files from Windows:

```text
\\wsl$
```

Example:

```text
\\wsl$\Ubuntu\home\your-username\
```

---

## 🔄 Workflow

### Development Flow

1. Write code in WSL
2. Test locally (control node)
3. Deploy to VM2 via SSH
4. Run services on VM2

---

### Example Deployment

```bash
scp app.py username@192.168.1.10:/home/username/
```

Run on VM2:

```bash
python3 app.py
```

---

## 🧪 Use Cases

* Remote server management
* Automation scripting
* Backend testing
* Mini DevOps lab
* AI/ML script deployment (CPU-based)

---

## ⚠️ Best Practices

* Keep projects inside WSL (`/home/...`)
* Use SSH keys instead of passwords
* Keep VM and WSL updated
* Avoid editing Linux files via Windows system paths

---

## 🔐 Security Improvements

### Setup SSH Key Authentication

On WSL:

```bash
ssh-keygen
ssh-copy-id username@192.168.1.10
```

Disable password login (on VM2):

```bash
sudo nano /etc/ssh/sshd_config
```

Set:

```text
PasswordAuthentication no
```

Restart SSH:

```bash
sudo systemctl restart ssh
```

---

## 🐞 Troubleshooting

### Cannot connect via SSH

* Check VM network (NAT/Bridged)
* Verify IP address
* Ensure SSH is running

---

### Connection refused

```bash
sudo systemctl restart ssh
```

---

### Slow performance

* Increase VM RAM
* Use SSD
* Avoid heavy apps in VM

---

## 📌 Future Enhancements

* Docker deployment
* Kubernetes cluster (multi-node)
* CI/CD pipeline integration
* Ansible automation (Control → Managed nodes)

---

## 👨‍💻 Author

**Anshu Aman**
B.Tech CSE (AI & ML)
SRM Institute of Science and Technology

---

## ⭐ Conclusion

This project simulates a **real-world infrastructure setup** where:

* WSL acts as a **control node**
* VMware Ubuntu acts as a **managed node**

It provides hands-on experience in:

* Linux environments
* Remote system management
* Development-to-deployment workflows

---

⭐ If you found this useful, consider starring the repository!
