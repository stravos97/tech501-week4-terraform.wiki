# Creating AWS Security Groups and EC2 Instances with Terraform

## Introduction
This guide will walk you through creating and configuring AWS security groups and EC2 instances using Terraform. We'll cover security group creation, EC2 instance configuration, and important Infrastructure as Code concepts.

### Prerequisites
- AWS account configured
- Terraform installed
- AWS CLI configured with appropriate credentials
- Basic understanding of AWS services

## Architecture Overview

### How Terraform Works with AWS
```
+------------------------+          +------------------+
|                        |          |                  |
|    Terraform Files     |          |   AWS Provider   |
|  (Infrastructure Code) |          |                  |
|                        |          |                  |
+------------------------+          +------------------+
         |                                  |
         | terraform init                   |
         | downloads provider               |
         v                                  v
+------------------------+          +------------------+
|                        |  plan    |                  |
|   Terraform Core      +--------->+    AWS API       |
|                        |  apply   |                  |
|                        +--------->+                  |
+------------------------+          +------------------+
         |                                  |
         |                                  v
         |                         +------------------+
         |                         |   AWS Services   |
         |                         |                  |
         |                         | - VPC            |
         |                         | - Security Group |
         |                         | - EC2 Instance   |
         |                         |                  |
         |                         +------------------+
         |                                  ^
         |          terraform.tfstate       |
         +----------------------------------+
```

### Architecture Components

1. **Terraform Files**
   - Contains infrastructure definition (main.tf, variables.tf)
   - Declares resources and their configurations
   - Written in HashiCorp Configuration Language (HCL)

2. **Terraform Core**
   - Processes configuration files
   - Creates execution plan
   - Manages state
   - Coordinates with AWS provider

3. **AWS Provider**
   - Plugin that enables Terraform to interact with AWS
   - Translates Terraform configurations to AWS API calls
   - Handles authentication and region-specific details

4. **AWS API**
   - Receives and processes requests
   - Manages AWS resources
   - Returns status and resource information

5. **AWS Services**
   - VPC: Network isolation
   - Security Group: Firewall rules
   - EC2 Instance: Compute resources

6. **State Management**
   - terraform.tfstate tracks current state
   - Enables drift detection
   - Maintains resource relationships

### Resource Dependencies
```
+-------------------+
|    Default VPC    |
|                  |
+-------------------+
         ^
         |
         v
+-------------------+
|  Security Group   |
|                  |
+-------------------+
         ^
         |
         v
+-------------------+
|   EC2 Instance    |
|                  |
+-------------------+
```

This architecture ensures:
- Clear separation of concerns
- Proper resource dependency management
- Consistent state tracking
- Secure and controlled AWS resource management

## Security Group Configuration

### Creating the Security Group
We'll create a security group that allows specific inbound traffic while maintaining security best practices. Here's the step-by-step process:

1. First, we need to define our AWS provider and get information about our default VPC:

```hcl
# Configure the AWS Provider
provider "aws" {
  region = "eu-west-1"  # Ireland region
}

# Get default VPC information
data "aws_vpc" "default" {
  default = true
}
```

### Understanding the VPC Configuration
- A VPC (Virtual Private Cloud) is a virtual network dedicated to your AWS account
- The default VPC is automatically created in each AWS region and comes with basic networking setup
- We need VPC information because:
  * Security groups are VPC-specific resources
  * Each security group must be associated with exactly one VPC
  * The VPC ID is required when creating security groups
- Using `data "aws_vpc"` block:
  * This is a data source that fetches information about existing resources
  * `default = true` tells Terraform to look for the default VPC
  * This approach is better than hardcoding the VPC ID because:
    - It's more portable across accounts
    - It automatically works in different regions
    - It follows infrastructure as code best practices

2. Create the security group with specific inbound rules:

```hcl
resource "aws_security_group" "app_sg" {
  name        = "tech501-firstname-tf-allow-port-22-3000-80"
  description = "Security group allowing ports 22, 3000, and 80"
  vpc_id      = data.aws_vpc.default.id

  # Allow SSH (Port 22) from localhost
  ingress {
    description = "SSH from localhost"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["YOUR_IP_ADDRESS/32"]  # Replace with your IP
  }

  # Allow Port 3000 from anywhere
  ingress {
    description = "Port 3000 from anywhere"
    from_port   = 3000
    to_port     = 3000
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  # Allow HTTP (Port 80) from anywhere
  ingress {
    description = "HTTP from anywhere"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  # Allow all outbound traffic
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "tech501-firstname-tf-allow-port-22-3000-80"
  }
}
```

### Understanding the Security Group Configuration
- The security group name includes 'tf' to indicate it was created by Terraform
- Port configurations explained:
  * Port 22 (SSH):
    - Restricted to your local IP for security
    - Uses CIDR notation with /32 to specify a single IP
    - Essential for secure remote access to your instance
  * Port 3000:
    - Open to all IPs (0.0.0.0/0)
    - Commonly used for Node.js applications
    - Required for public access to web applications running on this port
  * Port 80 (HTTP):
    - Open to all IPs (0.0.0.0/0)
    - Standard port for web traffic
    - Necessary for public access to web servers
- Egress rules:
  * Allow all outbound traffic (0.0.0.0/0)
  * Protocol "-1" means all protocols
  * Essential for:
    - Downloading updates
    - Making API calls
    - Connecting to other services
- The `vpc_id` parameter:
  * Links the security group to your VPC
  * Uses the data source we defined earlier
  * Ensures proper network isolation

## EC2 Instance Configuration

### Modifying the EC2 Instance
Here's how to configure an EC2 instance with our security group and SSH key:

```hcl
resource "aws_instance" "app_instance" {
  ami           = "ami-0c1c30571d2dae5c9"  # Ubuntu AMI ID
  instance_type = "t3.micro"
  
  # Attach the SSH key
  key_name = "Haashim Laptop"  # Replace with your key name
  
  # Enable public IP
  associate_public_ip_address = true
  
  # Attach the security group
  vpc_security_group_ids = [aws_security_group.app_sg.id]
  
  tags = {
    Name = "tech501-haashim-app"
  }
}
```

### Testing the Infrastructure
1. After applying the configuration:
   ```bash
   terraform init    # Initialize Terraform working directory
                    # Downloads required provider plugins
                    # Sets up backend for state storage
   
   terraform plan   # Creates an execution plan
                   # Shows what changes will be made
                   # Helps catch configuration errors
                   # Verifies credentials and connectivity
   
   terraform apply  # Executes the planned changes
                   # Creates/updates resources in AWS
                   # Updates state file
                   # Shows output of created resources
   ```

2. Verify security group attachment:
   - Check AWS Console
   - Use AWS CLI: `aws ec2 describe-instances`

3. Test connectivity:
   - SSH access (Port 22): `ssh -i your-key.pem ubuntu@instance-ip`
   - HTTP access (Port 80): Open browser to `http://instance-ip`
   - Port 3000 access: Open browser to `http://instance-ip:3000`

## Core Terraform Concepts

### Idempotency in Terraform
Idempotency is a key principle in Terraform that means:
- Running the same configuration multiple times produces the same result
- Subsequent applies won't make changes if the desired state matches current state
- Benefits:
  * Predictable infrastructure deployments
  * Safe to run repeatedly
  * Reduces risk of unintended changes
  * Helps maintain infrastructure consistency

### Configuration Drift
Configuration drift occurs when the actual state of your infrastructure differs from the defined configuration:
- Causes of drift:
  * Manual changes in cloud console
  * Changes by other tools or teams
  * Failed deployments
  * Emergency hotfixes
- How Terraform handles drift:
  * Detects differences between actual and desired state
  * Reports discrepancies during `terraform plan`
  * Can automatically correct drift during `terraform apply`
  * Helps maintain infrastructure consistency

### Immutable Infrastructure
Terraform follows an immutable infrastructure approach:
- Infrastructure is never modified in-place
- When changes are needed:
  * Existing resources are destroyed
  * New resources are created with updated configuration
- Benefits:
  * Predictable state
  * Easier rollbacks
  * Consistent environments
  * Eliminates configuration drift
  * Prevents snowflake servers
- Example:
  * If you change an EC2 instance type
  * Terraform will destroy the existing instance
  * Create a new instance with the new configuration
  * This ensures clean, predictable states

## Infrastructure as Code (IaC): Pull vs Push Configuration

### Pull Configuration
- Definition: Servers pull their configuration from a central server
- Tools: Chef, Puppet
- Characteristics:
  * Servers periodically check for updates
  * Requires agent installation
  * Good for large-scale deployments
  * Better for autonomous operation

### Push Configuration
- Definition: Central server pushes configuration to target servers
- Tools: Ansible
- Characteristics:
  * Central control of deployment timing
  * Usually agentless
  * Simpler to set up
  * Better for smaller deployments

### Terraform's Approach
Terraform uses a **Push** configuration model:
- Terraform pushes changes directly to cloud providers
- No agents required on managed resources
- Provides immediate feedback
- Maintains state file for tracking changes

### Which is Better?
The choice between push and pull depends on your needs:
- Push is better for:
  * Smaller deployments
  * Quick changes
  * Simple setups
  * Cloud infrastructure
- Pull is better for:
  * Large-scale deployments
  * Complex configurations
  * High availability requirements
  * Systems requiring autonomy

## Desired State vs Current State

### Understanding State in Terraform
- **Desired State**: Defined in your Terraform configuration files
  * What you want your infrastructure to look like
  * Declared in .tf files
  * Version controlled

- **Current State**: Actual infrastructure state
  * Stored in terraform.tfstate
  * Represents real-world resources
  * Used to plan changes

### How Terraform Handles State
1. Reads current state from state file
2. Compares with desired state in configuration
3. Determines required changes
4. Executes changes to match desired state

### Best Practices
1. Always use version control for configuration files
2. Store state files securely (preferably in backend storage like S3)
3. Use state locking to prevent concurrent modifications
4. Regularly backup state files
5. Use workspaces for managing multiple environments

## Conclusion
Understanding security groups, EC2 configuration, and Infrastructure as Code concepts is crucial for effective infrastructure management with Terraform. The push configuration model used by Terraform provides a robust and efficient way to manage cloud infrastructure, while proper state management ensures reliable and consistent deployments.
