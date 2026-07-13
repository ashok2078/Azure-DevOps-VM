# Azure VM + Docker + Nginx Hands-on Notes

## Project Name
Azure Docker Nginx Project

## Objective
Deploy an Nginx web server inside a Docker container on an Azure Ubuntu Virtual Machine.

---

# Step 1: Update Ubuntu

```bash
sudo apt update
```

Purpose:
Updates the package list from Ubuntu repositories.

---

# Step 2: Install Docker

```bash
sudo apt install docker.io -y
```

Purpose:
Installs Docker Engine.

---

# Step 3: Start Docker

```bash
sudo systemctl start docker
```

Purpose:
Starts the Docker service.

---

# Step 4: Enable Docker

```bash
sudo systemctl enable docker
```

Purpose:
Automatically starts Docker after every reboot.

---

# Step 5: Verify Docker

```bash
docker --version
```

Purpose:
Checks Docker version.

---

# Step 6: Check Docker Service

```bash
sudo systemctl status docker
```

Purpose:
Verifies Docker service is running.

---

# Step 7: List Running Containers

```bash
docker ps
```

Purpose:
Displays running Docker containers.

---

# Step 8: Run Hello World

```bash
docker run hello-world
```

Purpose:
Tests whether Docker is working correctly.

---

# Step 9: Run Nginx Container

```bash
docker run -d --name nginx -p 80:80 nginx
```

Purpose:
Runs an Nginx container in detached mode and maps host port 80 to container port 80.

Options:
-d = Detached mode
--name = Container name
-p = Port mapping

---

# Step 10: Verify Running Container

```bash
docker ps
```

Purpose:
Confirms that the Nginx container is running.

---

# Step 11: Test Locally

```bash
curl http://localhost
```

Purpose:
Checks if Nginx is responding locally.

---

# Step 12: Check HTTP Headers

```bash
curl -I http://localhost
```

Purpose:
Displays only HTTP response headers.

---

# Step 13: Check VM Private IP

```bash
hostname -I
```

Purpose:
Displays the VM's private IP address.

---

# Step 14: Test Private IP

```bash
curl http://172.16.0.4
```

Purpose:
Verifies Nginx is accessible using the VM's private IP.

---

# Step 15: Check Listening Ports

```bash
sudo ss -tulnp | grep :80
```

Purpose:
Shows which process is listening on port 80.

---

# Step 16: Check Docker Port Mapping

```bash
docker inspect nginx | grep -A5 PortBindings
```

Purpose:
Displays Docker port mapping information.

---

# Step 17: Check Firewall

```bash
sudo ufw status
```

Purpose:
Checks Ubuntu firewall status.

---

# Step 18: Check IPTables

```bash
sudo iptables -L -n
```

Purpose:
Displays Linux firewall rules.

---

# Step 19: Check Internet Connectivity

```bash
curl -I https://www.google.com
```

Purpose:
Verifies outbound internet connectivity.

---

# Azure Portal Configuration

Resource Group:
DevOps-RG

Virtual Machine:
Azure-DevOps-VM

Operating System:
Ubuntu Server 24.04 LTS

Size:
Standard_D2s_v3

Authentication:
SSH Key

Public Port:
22 (SSH)

Added Later:
HTTP (80)

---

# Azure NSG Configuration

Correct HTTP Rule

Source:
Any

Source Port:
*

Destination:
Any

Destination Port:
80

Protocol:
TCP

Action:
Allow

Priority:
310

---

# Issue Faced

Website was not opening in browser.

Reason:
Source Port was configured as 80 instead of * in Azure NSG.

Incorrect:

Source Port = 80

Correct:

Source Port = *

---

# Result

Successfully deployed Dockerized Nginx on Azure Virtual Machine.

Verified using:

Browser

http://20.114.162.84

curl http://localhost

curl http://172.16.0.4
