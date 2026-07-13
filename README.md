# Azure Docker Nginx Project

## Project Overview
<img width="1348" height="541" alt="image" src="https://github.com/user-attachments/assets/2e99af20-925b-4e8f-906e-af77df359343" />

This project demonstrates how to deploy a Dockerized Nginx web server on an Azure Virtual Machine.

## Technologies Used

- Microsoft Azure
- Ubuntu 24.04 LTS
- Docker
- Nginx
- Git
- GitHub

## Steps Performed

- Created Azure Virtual Machine
- Connected using SSH
- Installed Docker
- Pulled Nginx Docker Image
- Ran Nginx Container
- Configured Azure Network Security Group
- Allowed HTTP (Port 80)
- Verified website in browser

## Commands Used

```bash
sudo apt update
sudo apt install docker.io -y
sudo systemctl enable docker
sudo systemctl start docker
docker run -d --name nginx -p 80:80 nginx
docker ps
curl http://localhost
