
---

```markdown
#  Terraform Azure Infrastructure for React Application

## 📌 Overview

This project provisions a complete Azure infrastructure using **Terraform** to deploy and host a React application on a Linux Virtual Machine. It follows Infrastructure as Code (IaC) principles to automate cloud resource creation, ensuring scalability, consistency, and easy management.

---

##  Technologies Used

- Terraform
- Microsoft Azure
- Azure Virtual Machine (Ubuntu 20.04)
- Azure Virtual Network
- Azure Network Security Group
- Infrastructure as Code (IaC)

---

## Infrastructure Components

This Terraform configuration creates the following resources:

- Resource Group
- Virtual Network
- Subnet
- Network Security Group (NSG)
- Security Rules (SSH and HTTP)
- Public IP Address
- Network Interface
- Linux Virtual Machine (Ubuntu 20.04)

---

## Security Configuration

The Network Security Group allows:

| Port | Protocol | Purpose |
|------|----------|---------|
| 22   | TCP      | SSH access |
| 80   | TCP      | Web server access |

---

## 💻 Virtual Machine Details

- OS: Ubuntu 20.04 LTS
- Size: Standard_D2s_v3
- Public IP: Automatically assigned
- Username: azureuser

---

## 📂 Project Structure

```

terraform-react-azure/
│
├── main.tf
├── variables.tf
├── outputs.tf
├── .gitignore
└── README.md

```

---

## Deployment Steps

### 1. Initialize Terraform

```

terraform init

```

### 2. Validate Configuration

```

terraform validate

```

### 3. Plan Deployment

```

terraform plan

```

### 4. Apply Configuration

```

terraform apply

```

Type `yes` when prompted.

---

## Access the Virtual Machine

After deployment, Terraform will output the public IP.

Connect using SSH:

```

ssh azureuser@<public-ip>

```

---

## Destroy Infrastructure

To delete all resources and avoid charges:

```

terraform destroy

```

---

## Key Learning Outcomes

- Infrastructure automation using Terraform
- Azure cloud resource provisioning
- Virtual machine deployment and networking
- Network security configuration
- DevOps and cloud engineering best practices

---

## Author

**Karanam Krishna Bhuvan**

Aspiring Cloud and DevOps Engineer  
Skilled in Terraform, Azure, Python, and Infrastructure Automation

---
```

---

