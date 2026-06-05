# Terraform + Ansible Lab 🚀

A hands-on DevOps project demonstrating Infrastructure as Code (IaC), Configuration Management, and Container Deployment on AWS.

## Project Overview

This project provisions infrastructure using Terraform and configures servers using Ansible.

The workflow demonstrates how modern DevOps teams automate server provisioning, software installation, application deployment, and container management.

## Architecture

Terraform
↓
AWS EC2 Instance
↓
Security Group
↓
Terraform Outputs
↓
Ansible Inventory
↓
Nginx Deployment
↓
Custom Website Deployment
↓
Docker Installation
↓
Docker Container Deployment

## Features

### Terraform

- EC2 Instance provisioning
- Security Group automation
- Terraform Outputs
- Terraform Workspaces
  - default
  - dev
  - staging
  - prod

### Ansible

- Inventory management
- Ad-hoc commands (ping)
- Nginx installation
- Custom website deployment
- Docker installation
- Docker container deployment

### Docker

- Automated Docker installation
- Docker service management
- Nginx container deployment

## Technologies Used

- AWS EC2
- Terraform
- Ansible
- Docker
- Linux
- Git
- GitHub
- SSH

## Project Structure

text
terraform-ansible-lab/
│
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── provider.tf
│   └── outputs.tf
│
├── ansible/
│   ├── inventory.example
│   ├── nginx.yml
│   ├── docker.yml
│   ├── docker-nginx.yml
│   └── index.html
│
├── screenshots/
│
└── README.md


## Terraform Outputs

Example:

bash
terraform output


Output:

text
web_server_public_ip = "34.244.26.180"


## Inventory Setup

Copy the example inventory file:

bash
cp inventory.example inventory


Update with your server IP:

ini
[web]
YOUR_SERVER_IP ansible_user=ubuntu ansible_ssh_private_key_file=/home/ubuntu/ansible-key.pem


## Example Commands

### Terraform

bash
terraform workspace list

terraform workspace new dev

terraform apply


### Ansible Ping

bash
ansible web -i inventory -m ping


### Deploy Nginx

bash
ansible-playbook -i inventory nginx.yml


### Install Docker

bash
ansible-playbook -i inventory docker.yml


### Deploy Docker Container

bash
ansible-playbook -i inventory docker-nginx.yml


## Screenshots

### Ansible Ping

![Ansible Ping](screenshots/ansible-ping.png)

### Nginx Deployment

![Ansible Playbook](screenshots/ansible-playbook.png)

### Custom Website Deployment

![Custom Website](screenshots/custom-webpage-output.png)

### Idempotent Playbook Run

![Second Playbook Run](screenshots/second-playbook-run.png)

### Successful Curl Test

![Successful Curl](screenshots/successful-curl.png)

## Key Learning Outcomes

- Infrastructure as Code (IaC)
- Configuration Management
- Terraform Workspaces
- Terraform Outputs
- SSH Automation
- Docker Automation
- DevOps Tool Integration
- Terraform → Ansible Workflow

## Future Improvements

- Dynamic inventory generation
- Terraform + Ansible integration
- Docker Compose deployment
- Multi-container application deployment
- CI/CD automation with GitHub Actions

## Author

*Jolomi Ayu*

GitHub:
https://github.com/jolomiayu
