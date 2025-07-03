# azure-vmss
# 🚀 Azure VM Scale Set Deployment with Load Balancer

This project demonstrates the deployment of a scalable and highly available Azure Virtual Machine Scale Set (VMSS) integrated with an Azure Load Balancer. It includes autoscaling, secure networking, and automated application provisioning using cloud-init.

---

## 📌 Project Summary

| Category              | Details                                                                 |
|-----------------------|-------------------------------------------------------------------------|
| **Resource Group**    | `GL-VMSS-RG`                                                             |
| **VMSS Name**         | `gl-vmss-tio`                                                            |
| **Region**            | East US                                                                  |
| **OS Image**          | Ubuntu Server 22.04 LTS (x64 Gen2)                                       |
| **VM Size**           | Standard_DC1s_v2 (1 vCPU, 4 GiB RAM)                                     |
| **Orchestration**     | Flexible                                                                 |
| **Scaling**           | Autoscaling (2–5 instances)                                              |
| **Load Balancer**     | `GL-VMSS-LB` with public IP                                              |
| **Health Probe**      | HTTP on port 80 (`/health.html`)                                         |
| **Authentication**    | SSH key                                                                 |
| **App Deployment**    | Python-based LiftShift-Application via cloud-init                        |

---

## 🛠️ Technologies Used

| Azure Services             | Tools & Languages         |
|----------------------------|---------------------------|
| VM Scale Sets              | Python 3, pip, zip        |
| Azure Load Balancer        | Cloud-init (Linux VMs)    |
| Azure Virtual Network (VNet)| Azure Portal             |
| Network Security Groups    | SSH Key Authentication    |

---

## 🧱 Deployment Workflow

| Step | Action                                                                 |
|------|------------------------------------------------------------------------|
| 1️⃣   | Created resource group `GL-VMSS-RG`                                     |
| 2️⃣   | Deployed VMSS with autoscaling and availability zones                 |
| 3️⃣   | Provisioned app using cloud-init script (see below)                   |
| 4️⃣   | Created VNet, NIC, and NSG with rules for ports 22 and 80             |
| 5️⃣   | Configured Azure Load Balancer with health probe and rule             |
| 6️⃣   | Verified app availability via public IP                               |
| 7️⃣   | Deleted resource group to clean up all resources                      |

---

## 📄 Cloud-init Script

```bash
#!/bin/bash
APP_NAME=LiftShift-Application
apt update -y && apt -y install python3-pip zip
cd /opt
wget https://d6opu47qoi4ee.cloudfront.net/loadbal

