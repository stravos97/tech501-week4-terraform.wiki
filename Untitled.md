Login and use Azure CLI

![](images/IMG-121139.png)

![](images/IMG-121140.png)

![](images/IMG-121140-1.png)
![](images/IMG-121141.png)


Let me explain the issues we encountered and how we resolved them:

1. Resource Group Issue:

- Problem: Initially, the resource group was being marked for destruction because it existed in the Terraform state as a managed resource but was being referenced as a data source in the new configuration.
- Solution: We used `terraform state rm azurerm_resource_group.tech501` to remove it from Terraform's state and kept the data source block.
- Why it worked: This told Terraform to stop trying to manage the resource group directly and instead just reference it as an existing resource through the data source.

2. Network Resources Import:

- Problem: We encountered errors about existing resources (virtual network, subnet, and network security group) that Terraform tried to create but already existed in Azure.
- Solution: We imported each resource into Terraform's state using their Azure resource IDs:

```javascript
terraform import azurerm_virtual_network.tech501 "/subscriptions/.../virtualNetworks/tech501-haashim-subnet-vnet"
terraform import azurerm_network_security_group.tech501 "/subscriptions/.../networkSecurityGroups/tech501-haashim-nsg"
terraform import azurerm_subnet.tech501 "/subscriptions/.../subnets/tech501-haashim-subnet"
```

- Why it worked: This synchronized Terraform's state with the actual Azure resources, allowing Terraform to manage these resources without trying to recreate them.

1. Public IP SKU Issue:

- Problem: We got an error "static IP allocation must be used when creating Standard SKU public IP addresses"
- Solution: Changed the allocation_method from "Dynamic" to "Static" in the public IP resource configuration
- Why it worked: Azure requires static IP allocation for Standard SKU public IPs as a design requirement. This ensures stable IP addresses for resources that require high availability.

Key Learning Points:

2. Data Sources vs Resources:
    
    - Use data sources (data "...") to reference existing infrastructure
    - Use resources (resource "...") to create and manage new infrastructure
3. State Management:
    
    - Terraform state tracks what resources it manages
    - Use `terraform state rm` to stop managing resources
    - Use `terraform import` to start managing existing resources
4. Azure-specific Requirements:
    
    - Standard SKU public IPs require static allocation
    - Resource dependencies need to be properly managed (e.g., subnet depends on virtual network)

