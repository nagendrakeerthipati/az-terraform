# az-terraform
terraform practice

# End-to-End Azure DevOps Project

## Project Goal

Deploy a simple application into Azure AKS using:

* Terraform → Infrastructure provisioning
* Ansible → VM configuration
* Docker → Containerization
* Kubernetes → Deployment
* Azure Container Registry (ACR) → Image storage
* Azure DevOps/GitHub Actions → CI/CD

---

# Architecture

```text
Terraform
   ↓
Creates Azure Infra
   ↓
Resource Group
VNet
Subnets
VM
AKS
ACR
Storage Backend
   ↓
Ansible
   ↓
Configures VM
Installs Docker
Installs kubectl
Installs Helm
   ↓
Docker
   ↓
Builds App Image
Pushes to ACR
   ↓
Kubernetes
   ↓
Deploys App to AKS
```

---

# Project Structure

```text
project/
│
├── terraform/
│   ├── provider.tf
│   ├── backend.tf
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   ├── locals.tf
│   └── terraform.tfvars
│
├── ansible/
│   ├── inventory.ini
│   ├── install-tools.yml
│   └── roles/
│
├── app/
│   ├── index.html
│   └── Dockerfile
│
├── kubernetes/
│   ├── deployment.yaml
│   └── service.yaml
│
└── pipeline/
    └── azure-pipelines.yml
```

---

# Step 1 — Terraform Infrastructure

## provider.tf

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

provider "azurerm" {
  features {}
}
```

---

## variables.tf

```hcl
variable "location" {
  type    = string
  default = "West Europe"
}

variable "resource_group_name" {
  type    = string
  default = "devops-project-rg"
}
```

---

## locals.tf

```hcl
locals {
  common_tags = {
    environment = "dev"
    project     = "azure-devops-project"
    owner       = "nagendra"
  }
}
```

---

## main.tf

```hcl
resource "azurerm_resource_group" "rg" {
  name     = var.resource_group_name
  location = var.location

  tags = local.common_tags
}

resource "azurerm_virtual_network" "vnet" {
  name                = "project-vnet"
  address_space       = ["10.0.0.0/16"]
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
}

resource "azurerm_subnet" "subnet" {
  name                 = "vm-subnet"
  resource_group_name  = azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.vnet.name
  address_prefixes     = ["10.0.1.0/24"]
}

resource "azurerm_container_registry" "acr" {
  name                = "devopsacr1991"
  resource_group_name = azurerm_resource_group.rg.name
  location            = azurerm_resource_group.rg.location
  sku                 = "Basic"
  admin_enabled       = true
}

resource "azurerm_kubernetes_cluster" "aks" {
  name                = "devops-aks"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  dns_prefix          = "devopsaks"

  default_node_pool {
    name       = "default"
    node_count = 1
    vm_size    = "Standard_B2s"
  }

  identity {
    type = "SystemAssigned"
  }

  tags = local.common_tags
}
```

---

## outputs.tf

```hcl
output "resource_group_name" {
  value = azurerm_resource_group.rg.name
}

output "acr_login_server" {
  value = azurerm_container_registry.acr.login_server
}

output "aks_name" {
  value = azurerm_kubernetes_cluster.aks.name
}
```

---

# Terraform Commands

```bash
az login
terraform init
terraform plan
terraform apply
```

---

# Step 2 — Ansible Configuration

## inventory.ini

```ini
[vm]
20.10.10.10 ansible_user=azureuser
```

---

## install-tools.yml

```yaml
---
- name: Install DevOps Tools
  hosts: vm
  become: yes

  tasks:
    - name: Install Docker
      apt:
        name: docker.io
        state: present
        update_cache: yes

    - name: Install kubectl
      snap:
        name: kubectl
        classic: yes

    - name: Install Helm
      shell: curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

---

# Run Ansible

```bash
ansible-playbook -i inventory.ini install-tools.yml
```

---

# Step 3 — Simple Application

## app/index.html

```html
<h1>Hello from Azure DevOps Project</h1>
```

---

## app/Dockerfile

```dockerfile
FROM nginx
COPY index.html /usr/share/nginx/html/index.html
```

---

# Docker Commands

```bash
docker build -t devopsapp:v1 .
```

---

# Login to ACR

```bash
az acr login --name devopsacr1991
```

---

# Push Image

```bash
docker tag devopsapp:v1 devopsacr1991.azurecr.io/devopsapp:v1

docker push devopsacr1991.azurecr.io/devopsapp:v1
```

---

# Step 4 — Kubernetes Deployment

## deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: devops-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: devops-app
  template:
    metadata:
      labels:
        app: devops-app
    spec:
      containers:
      - name: devops-app
        image: devopsacr1991.azurecr.io/devopsapp:v1
        ports:
        - containerPort: 80
```

---

## service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: devops-service
spec:
  type: LoadBalancer
  selector:
    app: devops-app
  ports:
  - port: 80
    targetPort: 80
```

---

# Connect to AKS

```bash
az aks get-credentials \
  --resource-group devops-project-rg \
  --name devops-aks
```

---

# Deploy to AKS

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

---

# Verify

```bash
kubectl get pods
kubectl get svc
```

---

# Step 5 — CI/CD Pipeline (Basic)

## azure-pipelines.yml

```yaml
trigger:
- main

pool:
  vmImage: ubuntu-latest

steps:
- script: |
    terraform init
    terraform plan
  displayName: Terraform Plan

- script: |
    docker build -t devopsapp:v1 .
  displayName: Build Docker Image
```

---

# What You Learn from This Project

## Terraform

* Providers
* Resources
* Variables
* Outputs
* Locals
* Tags
* AKS
* ACR
* Networking

---

## Ansible

* Inventory
* Playbooks
* Package installation
* Configuration management

---

## Docker

* Dockerfile
* Build
* Push

---

## Kubernetes

* Deployments
* Services
* Scaling
* LoadBalancer

---

## Azure

* Resource Groups
* VNet
* AKS
* ACR
* Authentication

---

# Recommended Next Improvements

After completing this basic version:

1. Add Terraform modules
2. Add remote backend
3. Add Helm charts
4. Add Ingress Controller
5. Add monitoring
6. Add GitHub Actions/Azure DevOps CI/CD
7. Add Key Vault integration
8. Add multiple environments

---

# Step-by-Step Execution Order

Follow this exact order while practicing:

## Phase 1 — Terraform Infrastructure

Run locally:

```bash
az login
terraform init
terraform plan
terraform apply
```

Verify in Azure Portal:

* Resource Group
* VNet
* Subnet
* VM
* AKS
* ACR

---

## Phase 2 — SSH Into VM

Get VM IP:

```bash
terraform output
```

SSH:

```bash
ssh azureuser@PUBLIC_IP
```

---

## Phase 3 — Install Ansible Inside VM

```bash
sudo apt update
sudo apt install ansible -y
```

Verify:

```bash
ansible --version
```

---

## Phase 4 — Install Docker

```bash
sudo apt install docker.io -y
```

Verify:

```bash
docker --version
```

---

## Phase 5 — Install kubectl

```bash
sudo snap install kubectl --classic
```

Verify:

```bash
kubectl version --client
```

---

## Phase 6 — Connect to AKS

Run from local machine:

```bash
az aks get-credentials \
  --resource-group devops-project-rg \
  --name devops-aks
```

Verify:

```bash
kubectl get nodes
```

---

## Phase 7 — Build Docker Image

Go to app folder:

```bash
docker build -t devopsapp:v1 .
```

---

## Phase 8 — Login to ACR

```bash
az acr login --name devopsacr1991
```

---

## Phase 9 — Push Docker Image

```bash
docker tag devopsapp:v1 devopsacr1991.azurecr.io/devopsapp:v1

docker push devopsacr1991.azurecr.io/devopsapp:v1
```

---

## Phase 10 — Deploy to AKS

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

Verify:

```bash
kubectl get pods
kubectl get svc
```

---

## Phase 11 — Open Application

Get external IP:

```bash
kubectl get svc
```

Open:

```text
http://EXTERNAL-IP
```

---

# Interview Topics Covered by This Project

You can confidently explain:

* Infrastructure as Code
* Azure networking
* AKS provisioning
* Docker containerization
* Kubernetes deployments
* Configuration management
* CI/CD automation
* Terraform state management
* Azure authentication
