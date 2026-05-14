# Azure Private Storage with Private Endpoint (Fully Isolated Architecture)

## 📋 Overview

This project implements a fully isolated Azure Storage Account accessible only through a Private Endpoint inside a Virtual Network. All traffic flows through Azure’s private backbone network, ensuring high security, low latency, and enterprise-grade compliance.

All resources were created manually using the **Azure Portal**, and at the final stage, the infrastructure was exported as an **ARM template (templatetp2.json)** for analysis and understanding of Infrastructure-as-Code structure. No IaC deployment was used.

---

## 🏗️ Architecture

![Architecture Diagram](tp2.png)

---

## 🧱 Components

| Component | Description |
|-----------|-------------|
| Private Endpoint | Provides private IP (10.0.0.4) for secure storage access |
| Network Interface | Connects Private Endpoint to VNet |
| Virtual Network (VNet) | Isolated network (10.0.0.0/16) |
| Storage Account | Blob storage with public access disabled |
| Network Security Group (NSG) | Controls inbound/outbound traffic |

---

## 🌐 Subnet Structure

- **Database Subnet (10.0.0.0/24)**
  - Hosts Private Endpoint
  - Service endpoint enabled for Microsoft.Storage

- **Web Subnet (10.0.1.0/24)**
  - Protected by NSG (`nsg-web`)
  - Allows HTTPS (443) only

---

## 🔄 Traffic Flow
Client VM (Inside VNet)
↓
Subnet (10.0.x.x)
↓
Private Endpoint (10.0.0.4)
↓
Azure Backbone Network
↓
Storage Account (Private Only)


---

## ✨ Key Features

- 🔒 Zero public exposure (public access disabled)
- 🌐 Full network isolation inside VNet
- 🛡️ NSG-based traffic filtering
- ⚡ Low latency via Azure backbone
- 🔐 HTTPS-only communication (port 443)
- 📊 Optimized storage access via Private Link

---

## 🛠️ Resources Used

| Resource | Name | Purpose |
|----------|------|---------|
| Virtual Network | Vnet | Network isolation |
| Storage Account | 92929 | Blob storage |
| Private Endpoint | private-endpoint | Secure access |
| Network Security Group | nsg-web | Traffic filtering |
| Subnets | DataBase / Web | Segmentation |

---

## 🚀 Deployment

### 🔹 Azure Portal (Main Method)

All infrastructure was created manually using Azure Portal:

---

## ✨ Key Features

- 🔒 Zero public exposure (public access disabled)
- 🌐 Full network isolation inside VNet
- 🛡️ NSG-based traffic filtering
- ⚡ Low latency via Azure backbone
- 🔐 HTTPS-only communication (port 443)
- 📊 Optimized storage access via Private Link

---

## 🛠️ Resources Used

| Resource | Name | Purpose |
|----------|------|---------|
| Virtual Network | Vnet | Network isolation |
| Storage Account | 92929 | Blob storage |
| Private Endpoint | private-endpoint | Secure access |
| Network Security Group | nsg-web | Traffic filtering |
| Subnets | DataBase / Web | Segmentation |

---

## 🚀 Deployment

### 🔹 Azure Portal (Main Method)
All infrastructure was created manually using Azure Portal:
1/Create Virtual Network
2/Create Subnets (Web + Database)
3/Deploy Storage Account
4/Disable public network access
5/Create Private Endpoint
6/Auto-generate NIC
7/Configure NSG rules
8/Validate connectivity

### 🔹 Final Step (Analysis Only)

- Exported **ARM template (templatetp2.json)** from Azure Portal  
- Used only for analysis and learning IaC structure  
- Deployment was NOT done using ARM or CLI
