# Configuring an Azure Gateway Load Balancer for a Network Virtual Appliance

## Objective

Configure a Gateway Load Balancer chained to a Standard Load Balancer, with a network virtual appliance in the backend pool using VXLAN tunnel interfaces.

## Resources Created

- Gateway Load Balancer `LoadBalancer-gw`, Gateway SKU, in East US, frontend `FrontEnd` at `10.1.0.4`
- Standard Load Balancer `LoadBalancer` in East US
- Public IP address `loadbalancerip`, static Standard IPv4 `135.234.222.252`
- Virtual network `vnet` with address space `10.1.0.0/16`
- Subnet `myBackendSubnet` with address prefix `10.1.0.0/24`
- Subnet `AzureBastionSubnet` with address prefix `10.1.1.0/26`
- Network virtual appliance `NVA`, Standard B2s, Windows Server 2019, private IP `10.1.0.5`
- Network security group `NSG` with allow-all inbound and outbound rules
- Network interface `nva602` for the NVA

## Implementation

### 1. Review the virtual network

Reviewed `vnet` and its backend and Bastion subnets hosting the appliance and load balancer infrastructure.

![Virtual network](images/01-virtual-network.png)

### 2. Review the network security group

Inspected `NSG` and its inbound and outbound allow rules for traffic through the backend subnet.

![Network security group](images/02-network-security-group.png)

### 3. Configure the Gateway Load Balancer

Inspected `LoadBalancer-gw`, its Gateway SKU, backend pool, VXLAN tunnel interfaces, and TCP health probe on port 80.

![Gateway Load Balancer](images/03-gateway-load-balancer.png)

### 4. Configure the backend pool

Configured `BackendPool` with internal port 10800 and external port 10801, and associated the NVA IP configuration `ipconfig1` at `10.1.0.5`.

![Backend pool NVA](images/04-backend-pool-nva.png)

### 5. Review the network virtual appliance

Inspected the `NVA` virtual machine, its size, operating system, and networking properties.

![NVA virtual machine](images/05-nva-virtual-machine.png)

### 6. Configure the frontend IP

Inspected frontend configuration `myFrontEndip` with public IP `135.234.222.252`, chained to the Gateway Load Balancer frontend.

![Frontend IP configuration](images/06-frontend-ip-configuration.png)

### 7. Review the Standard Load Balancer

Inspected the companion Standard Load Balancer `LoadBalancer` and its frontend IP binding.

![Standard Load Balancer](images/07-standard-load-balancer.png)

### 8. Verify the NIC binding

Verified that network interface `nva602` references the Gateway Load Balancer frontend `LoadBalancer-gw/FrontEnd` in `myBackendSubnet`.

![NIC IP configurations](images/08-nic-ip-configurations.png)

## Validation

Reviewed the resource group to confirm the Gateway Load Balancer, Standard Load Balancer, virtual network, Bastion host, NVA, public IP addresses, network interface, and disk in East US, with the NVA bound into the Gateway Load Balancer data path.

![Resource group resources](images/09-resource-group-resources.png)

## Key Learnings

- Gateway Load Balancer chaining to a Standard Load Balancer frontend
- VXLAN tunnel interfaces for network virtual appliances
- Backend pool and health probe configuration
- NIC-level Gateway Load Balancer association
