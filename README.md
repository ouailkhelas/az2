
## 📋 Overview

This project implements a fully isolated Azure Storage Account accessible only through a Private Endpoint within a Virtual Network. All traffic flows through Azure's private backbone network, ensuring maximum security, low latency, and compliance with enterprise security standards.

## 🏗️ Architecture

![Architecture Diagram](tp2.png)

### Components

| Component | Description |
|-----------|-------------|
| **Private Endpoint** | Provides private IP (10.0.0.4) for secure storage access |
| **Network Interface (NIC)** | Connects the Private Endpoint to the VNet |
| **Virtual Network (VNet)** | Isolated network environment with address space 10.0.0.0/16 |
| **Storage Account** | Blob storage with public access disabled |
| **Network Security Group (NSG)** | Controls traffic with allow/deny rules |

### Subnet Structure

- **DataBase Subnet** (10.0.0.0/24)
  - Hosts the Private Endpoint
  - Service endpoints enabled for Microsoft.Storage
  
- **Web Subnet** (10.0.1.0/24)
  - Protected by NSG (nsg-web)
  - HTTPS traffic allowed (port 443)

### 🔄 Traffic Flow

```
Client VM (inside VNet)
        ⬇
    Subnet (10.0.x.x)
        ⬇
Private Endpoint (10.0.0.4)
        ⬇
Azure Backbone Network
        ⬇
Storage Account (Blob Service)
```

## ✨ Key Features

- 🔒 **Zero Public Exposure** — Storage account public access completely disabled
- 🌐 **Network Isolation** — All traffic confined within VNet boundaries
- 🛡️ **NSG Protection** — Granular traffic control with security rules
- ⚡ **Low Latency** — Direct connection via Azure backbone
- 🔐 **HTTPS Only** — Port 443 allowed, all other traffic denied
- 📊 **Service Endpoints** — Optimized routing for Azure Storage

## 🛠️ Resources Deployed

| Resource Type | Name | Purpose |
|--------------|------|---------|
| Virtual Network | `Vnet` | Network isolation |
| Storage Account | `92929` | Blob storage |
| Private Endpoint | `private-endpoint` | Secure connectivity |
| Network Interface | Auto-generated | NIC for Private Endpoint |
| Network Security Group | `nsg-web` | Traffic filtering |
| Subnets | `DataBase`, `Web` | Network segmentation |

## 🚀 Deployment

### Prerequisites

- Azure subscription with appropriate permissions
- Azure CLI installed ([Download here](https://docs.microsoft.com/cli/azure/install-azure-cli))
- PowerShell or Bash terminal

### Option 1: Azure Portal

1. Navigate to **Create a resource** > **Template deployment**
2. Select **Build your own template in the editor**
3. Upload `templatetp2.json`
4. Fill in parameters and click **Review + Create**

### Option 2: Azure CLI

```bash
# Login to Azure
az login

# Create resource group
az group create \
  --name rg-private-storage \
  --location eastus

# Deploy ARM template
az deployment group create \
  --resource-group rg-private-storage \
  --template-file templatetp2.json \
  --parameters \
    virtualNetworks_Vnet_name="Vnet" \
    storageAccounts_92929_name="mystorageaccount" \
    networkSecurityGroups_nsg_web_name="nsg-web" \
    privateEndpoints_private_endpoint_name="private-endpoint"
```

### Option 3: PowerShell

```powershell
# Connect to Azure
Connect-AzAccount

# Create resource group
New-AzResourceGroup -Name "rg-private-storage" -Location "eastus"

# Deploy template
New-AzResourceGroupDeployment `
  -ResourceGroupName "rg-private-storage" `
  -TemplateFile "templatetp2.json" `
  -Mode Incremental
```

## 🔐 Security Configuration

### Network Security Group Rules

| Rule Name | Priority | Direction | Protocol | Port | Action |
|-----------|----------|-----------|----------|------|--------|
| allow-HTTPS | 100 | Inbound | TCP | 443 | Allow |
| deny-allTraffic | 110 | Inbound | * | * | Deny |

### Storage Account Settings

- **Public Network Access**: Denied
- **Default Network Action**: Deny
- **Virtual Network Rules**: Allow only from DataBase subnet
- **HTTPS Traffic Only**: Enforced
- **Access Tier**: Cold
- **Replication**: Locally Redundant Storage (LRS)

### Private Endpoint Configuration

- **Private IP**: 10.0.0.4
- **FQDN**: 92929.blob.core.windows.net
- **Target Service**: Blob Storage
- **Connection Status**: Auto-approved

## 🧪 Testing & Validation

### Step 1: Verify Private Endpoint

```bash
# Check Private Endpoint status
az network private-endpoint show \
  --resource-group rg-private-storage \
  --name private-endpoint \
  --query '{Name:name, ProvisioningState:provisioningState, PrivateIP:customDnsConfigs[0].ipAddresses[0]}'
```

### Step 2: Test from Inside VNet

Deploy a test VM in the VNet and verify connectivity:

```bash
# From inside the VM
nslookup 92929.blob.core.windows.net
# Should resolve to 10.0.0.4

# Test blob access
az storage blob list \
  --account-name 92929 \
  --container-name testcontainer \
  --auth-mode login
```

**Expected Result**: ✅ Success

### Step 3: Test from Public Internet

Try accessing from outside the VNet:

```bash
# From your local machine or public internet
curl https://92929.blob.core.windows.net
```

**Expected Result**: ❌ Connection denied or timeout

## 📊 Network Architecture Details

```
VNet (10.0.0.0/16)
│
├── DataBase Subnet (10.0.0.0/24)
│   ├── Private Endpoint (10.0.0.4)
│   └── Service Endpoint: Microsoft.Storage
│
└── Web Subnet (10.0.1.0/24)
    ├── NSG: nsg-web
    ├── Allow: HTTPS (443)
    └── Deny: All other traffic
```

## 🎯 Use Cases

- **Enterprise Data Storage** — Secure document and file storage
- **Backup & Archive** — Long-term data retention with cold tier
- **Compliance Requirements** — GDPR, HIPAA, SOC 2 compliance
- **Multi-Tier Applications** — Isolated database layer storage
- **DevOps Pipelines** — Secure artifact storage
- **Data Lakes** — Analytics workloads with private access

## 🔧 Customization

### Change Storage Tier

Modify the `accessTier` property in the template:

```json
"accessTier": "Hot"  // Options: Hot, Cool, Cold
```

### Add Additional Subnets

Add to the `subnets` array in VNet configuration:

```json
{
  "name": "App",
  "properties": {
    "addressPrefixes": ["10.0.2.0/24"]
  }
}
```

### Modify NSG Rules

Update the `securityRules` array:

```json
{
  "name": "allow-SSH",
  "properties": {
    "protocol": "TCP",
    "destinationPortRange": "22",
    "access": "Allow",
    "priority": 105
  }
}
```

## 📚 Additional Resources

- [Azure Private Link Documentation](https://docs.microsoft.com/azure/private-link/)
- [Azure Storage Security Guide](https://docs.microsoft.com/azure/storage/common/storage-security-guide)
- [ARM Template Reference](https://docs.microsoft.com/azure/templates/)
- [Network Security Best Practices](https://docs.microsoft.com/azure/security/fundamentals/network-best-practices)

## 🐛 Troubleshooting

### Issue: Cannot access storage account

**Solution**: Verify you're accessing from within the VNet and DNS resolves to the private IP.

```bash
nslookup <storage-account>.blob.core.windows.net
# Should return 10.0.0.4
```

### Issue: Private Endpoint not working

**Solution**: Check that:
- Private Endpoint is in "Succeeded" state
- Subnet has `privateEndpointNetworkPolicies` set to `Disabled`
- Storage account has correct VNet rules


## 👤 Author

**Ouail Mokhtar Khelas**



**Built with 💙 for Azure Security**
