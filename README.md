# 🚀 Terraform Azure Virtual Machine

This project provisions an Azure Linux Virtual Machine using Terraform with variables for better reusability and maintainability.

## 📌 Resources Created

* Azure Resource Group
* Virtual Network (VNet)
* Subnet
* Public IP
* Network Interface Card (NIC)
* Linux Virtual Machine

## 📂 Project Structure

```bash
terraform-azure-virtual-machine/
│
├── main.tf
├── variables.tf
├── terraform.tfvars
├── provider.tf
├── .gitignore
└── README.md
```

## ⚙️ Prerequisites

Before starting make sure you have:

* Terraform installed
* Azure account
* Azure CLI installed
* Logged into Azure

```bash
az login
```

## 🚀 Initialize Terraform

```bash
terraform init
```

## 📋 Validate Configuration

```bash
terraform validate
```

## 📄 Preview Infrastructure

```bash
terraform plan
```

## ▶️ Deploy Infrastructure

```bash
terraform apply
```

Type:

```bash
yes
```


## 📤 Outputs

After deployment:

* Virtual Machine Name
* Public IP Address

## 🔐 Note

Avoid storing passwords directly inside code. Use:

* Azure Key Vault
* Environment variables
* Secure pipeline variables

## 👨‍💻 Author

Ranjeet Kumar

Created using Terraform and Azure
