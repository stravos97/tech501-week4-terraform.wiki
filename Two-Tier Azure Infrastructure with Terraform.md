
This project creates a secure two-tier application infrastructure in Azure using Terraform. It consists of a web application tier and a database tier, with appropriate networking and security configurations.

## Architecture Overview

The infrastructure is divided into the following tiers:

- **Application Tier:**
    
    - Hosts a Linux VM in a public subnet.
    - Exposes the application via a public IP for web access.
    - Secured using a dedicated Network Security Group (NSG) allowing only essential inbound traffic (SSH on port 22 and HTTP on port 80).
- **Database Tier:**
    
    - Hosts a Linux VM in a private subnet.
    - Isolates the database by disallowing direct internet access.
    - Uses an NSG that only permits traffic from the application subnet (e.g., MongoDB on port 27017, SSH on port 22, and an optional port 3000).
- **Networking:**
    
    - A shared Virtual Network (VNet) forms the backbone, subdivided into public and private subnets.
    - Inter-tier communication is secured and controlled through proper NSG configurations.




![](images/IMG-131303-1.png)
  
  ![](images/IMG-131330.png)
## Prerequisites

Ensure you have the following before proceeding:

1. **Azure Account and Subscription:** Active and properly configured.
2. **Azure CLI:** Installed and authenticated.
3. **Terraform:** Version 1.0.0 or newer.
4. **SSH Key Pair:** For secure VM access.

## Project Structure

```

create-azure-two-tier/

├── main.tf # Main configuration file

├── variables.tf # Variable definitions

├── outputs.tf # Output definitions

└── modules/ # Modular components

├── vnet/ # Virtual Network configuration

├── network/ # Network interface and security

└── compute/ # Virtual machine configurations

```

## Configuration Breakdown

### Provider Configuration (main.tf)

In `main.tf`, the Azure provider is configured:
  
```hcl

provider "azurerm" {

features {}

subscription_id = var.subscription_id

resource_provider_registrations = var.resource_provider_registrations

}

```

This block configures the Azure provider:

- **`features {}`**: A mandatory empty block for the Azure provider.
- **`subscription_id`**: Specifies your Azure subscription.
- **`resource_provider_registrations`**: Controls automatic registration of Azure resource providers.
### 2. Virtual Network Module (`modules/vnet`)

This module creates the shared network foundation:

- Establishes a single Virtual Network (VNet) for both tiers.
- Defines the overall network address space.
- Enables secure communication between the application and database tiers.

### 3. Application Tier

#### a. Network Configuration (`modules/network`)

- **Public Subnet:**
    - Provides internet-facing resources.
    - Allocates a public IP for external access.
- **NSG Rules:**
    - Allow inbound SSH (port 22) for administration.
    - Allow inbound HTTP (port 80) for web traffic.
- **Network Interface:**
    - Connects the VM to the subnet with an associated public IP.

#### b. Compute Configuration (`modules/compute`)

- Provisions a Linux VM with customizable size.
- Configures an OS disk with specific caching and storage settings.
- Uses a custom data script to set up the application.
- Implements SSH key authentication.
- Connects to the database via its private IP.

### 4. Database Tier

#### a. Network Configuration (`modules/network`)

- **Private Subnet:**
    - Hosts resources with no direct internet access.
- **NSG Rules:**
    - Permit MongoDB (port 27017) traffic only from the application subnet.
    - Allow SSH (port 22) exclusively from the application subnet.
    - Optionally allow additional port (e.g., 3000) traffic from the application subnet.
- **Network Interface:**
    - Configured with a private IP only.

#### b. Compute Configuration (`modules/compute`)

- Deploys a Linux VM with configurable specifications.
- Sets up OS disk options and SSH key authentication.
- Runs a basic initialization script.
## Security Features

- **Network Isolation:**  
    The database tier resides in a private subnet, preventing direct access from the internet.
    
- **Network Security Groups (NSGs):**
    
    - **App NSG:** Permits only necessary ports (22 and 80).
    - **DB NSG:** Restricts inbound connections to ports 22, 27017, and 3000 only from the application subnet.
- **Authentication:**  
    Uses SSH key-based authentication exclusively, with password-based access disabled and no shared credentials between tiers.
## Deployment Instructions

1. Initialize Terraform:

```bash

terraform init

```

This downloads required providers and modules.

1. Review the variables:

- Copy variables.tf to terraform.tfvars

- Fill in your specific values:

- subscription_id

- resource_group_name

- SSH key path

- VM sizes and names

- Network address spaces

1. Plan the deployment:

```bash

terraform plan

```

Review the planned changes carefully.

1. Apply the configuration:

```bash

terraform apply

```

Type 'yes' when prompted.

1. Verify deployment:

- Check Azure portal for resources

- Try SSH into app VM

- Verify app can connect to database

## Common Operations

### Connecting to VMs

1. App VM (direct SSH):

```bash

ssh -i <path-to-private-key> adminuser@<app-vm-public-ip>

```

1. DB VM (through app VM):

```bash

# First SSH to app VM, then to DB VM

ssh -i <path-to-private-key> adminuser@<db-vm-private-ip>

```

### Checking Logs

2. Application logs:

```bash

# On app VM

pm2 logs

```

### Destroying Infrastructure

To remove all created resources:

```bash

terraform destroy

```

Review carefully before confirming.

## Troubleshooting

- **Connection Issues:**
    
    - Confirm that NSG rules are correctly applied.
    - Check the status of the VMs.
    - Verify that the private IP addresses are correctly assigned.
- **Database Connectivity:**
    
    - Ensure MongoDB is running on the DB VM.
    - Validate the connection string.
    - Confirm that port 27017 is open and restricted to the application subnet.
- **Application Issues:**
    
    - Use `pm2 status` to inspect the application process.
    - Verify that environment variables are properly configured.
    - Review application logs for error messages.
## Variables Reference

### Required Variables:

- **`subscription_id`**: Your Azure subscription ID.
- **`resource_group_name`**: Name of an existing Azure resource group.
- **`admin_username`**: The administrator username for the VMs.
- **`ssh_key_path`**: Path to your SSH public key.
### Optional Variables (with defaults):

- `vm_size`: VM size (default: "Standard_DS1_v2")

- `location`: Azure region (default: resource group location)

- `vnet_address_space`: VNet address range

- `app_subnet_address_prefix`: App subnet range

- `db_subnet_address_prefix_db`: DB subnet range

  
## Outputs


- `app_public_ip`: Public IP of the application VM

- `app_private_ip`: Private IP of the application VM

- `db_private_ip`: Private IP of the database VM

## Step-by-Step Deployment Process

1. **Virtual Network Setup:**
    
    - Create a VNet module (`modules/vnet/`) to handle base networking.
    - Define a large enough address space (e.g., VNet: `10.0.0.0/16`, App Subnet: `10.0.1.0/24`, DB Subnet: `10.0.2.0/24`).
2. **Network Module Creation (`modules/network/`):**
    
    - Develop a flexible module that can provision both public and private subnets.
    - Implement conditional public IP allocation and set up dynamic NSG rules.
    - Expose outputs for IP addresses and network interface IDs.
3. **Compute Module Setup (`modules/compute/`):**
    
    - Create a reusable module to provision VMs for both tiers.
    - Include a conditional custom data script based on the VM role.
    - Configure OS disk settings and enable SSH key authentication.
4. **Database Tier Implementation:**
    
    - Deploy the DB VM within a private subnet.
    - Apply NSG rules to allow MongoDB (port 27017) and restricted SSH (port 22) traffic only from the application subnet.
    - Omit public IP allocation for added security.
5. **Application Tier Implementation:**
    
    - Deploy the App VM in a public subnet.
    - Allocate a public IP and configure corresponding NSG rules.
    - Set environment variables so the App VM connects to the DB VM via its private IP.
6. **Security Implementation:**
    
    - Apply distinct NSGs for the App and DB tiers.
    - Enforce minimal inbound/outbound rules.
    - Use SSH key-based authentication exclusively.
7. **Module Integration:**
    
    - Integrate all modules in the main configuration (`main.tf`).
    - Manage resource dependencies and variable passing.
    - Output critical information for verification.
8. **Testing and Verification:**
    
    - Test SSH access to the App VM.
    - Ensure the DB VM is accessible only through the App VM.
    - Confirm MongoDB connectivity and review NSG rules.
    - Validate overall application functionality.

