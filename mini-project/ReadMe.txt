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