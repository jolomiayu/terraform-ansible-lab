# Terraform Ansible Lab

A hands-on DevOps project demonstrating Infrastructure as Code, Configuration Management, and Container Deployment on AWS.

## Architecture

Terraform
→ EC2 Instance
→ Security Group
→ Terraform Outputs

Ansible
→ Inventory
→ Nginx Installation
→ Website Deployment
→ Docker Installation
→ Docker Container Deployment

## Features

- Terraform Workspaces (dev, staging, prod)
- EC2 provisioning with Terraform
- Security Group automation
- Terraform Outputs
- Ansible Inventory Management
- Nginx deployment automation
- Custom website deployment
- Docker installation automation
- Docker container deployment automation

## Technologies

- AWS EC2
- Terraform
- Ansible
- Docker
- Linux
- SSH

## Key Learning Outcomes

- Infrastructure as Code
- Configuration Management
- Environment Isolation
- Terraform Outputs
- Container Deployment
- DevOps Automation

## Project Structure

terraform/
ansible/
├── inventory
├── nginx.yml
├── docker.yml
├── docker-nginx.yml
├── index.html
