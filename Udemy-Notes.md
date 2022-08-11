### PowerShell
```
   Install: 
      brew install powershell
   Enter powerShell CLI:
      pwsh
   Check Azure package installed on powershell:
      Get-Module -Name Az -ListAvailable
   Install Azure package:
      Install-Module -Name Az -Scope CurrentUser -Repository PSGallery -Force
   Connect to Azure Account:
      Connect-AzAccount

```
### Azure Virtual Machine
```
 Basic:
   Create a Resource -> Compute -> Virtual Machine
   Availability 
      No infrastructure redundancy required
      Availability Zones
      Virtual Machine Scale Set
      Availability Set
   Azure Spot Instance - you might or might not get the VM
 Disk:
   Encryption type:
      Encryption at rest with platform-managed key
      Encryption at rest with customer-managed key
      Double encryption with platform-managed key and customer-managed key
 Networking:
   load balancing option:
      None
      Azure load balancer
      Application gateway
 Templates:
   We can download template while creating VM on Azure portal and we can use it to create script
```
#### Azure Virtual Machine - PowerShell
```
You can open PowerShell on Azure portal or go to shell.azure.com
Commands to create VM via PowerShell:
  Create a resource Group:
    > New-AzResourceGroup -Name pwrsgroup -Location 'EastUS'
  Create new VM: (Default windows 2016 image it uses)
    > New-AzVM -ResouceGroupName 'pwrsgroup' -Location 'EastUS' -Name 'pwrsdemo' -PublicIpAddressName 'myPublicIP' -OpenPort 80,443,3389 

local installed version:
  Login to Azure account:
    > Connect-AzAccount
  List all existing VMs:
    > Get-AzVm
  Create new VM: (Default windows 2016 image it uses)
    > New-AzVM -ResouceGroupName 'pwrsgroup' -Location 'EastUS' -Name 'pwrsdemo' -VirtualNetworkName 'myNewVNet' -SubnetName 'default' -SecurityGroupName 'mynewNSG'  -PublicIpAddressName 'myPublicIP' -OpenPort 80,3389 
  Stop the VM:
    > Stop-AzVm -Name 'pwrsdemo' -SecurityGroupName 'mynewNSG'

```
#### Azure Virtual Machine - BASH-CLI
```
You can open BASH on Azure portal or go to shell.azure.com
Commands to create VM via PowerShell:
  Create a resource Group:
    > az group create --name cligroup --location eastus
  Create new VM: (Default windows 2016 image it uses)
    > az vm create --resource-group cligroup --name aznewvm2 --image win2016datacenter --admin-name aztestuser

local installed version:
  Login to Azure account:
    > Connect-AzAccount
  List all existing VMs:
    > Get-AzVm
  Create new VM: (Default windows 2016 image it uses)
    > New-AzVM -ResouceGroupName 'pwrsgroup' -Location 'EastUS' -Name 'pwrsdemo' -VirtualNetworkName 'myNewVNet' -SubnetName 'default' -SecurityGroupName 'mynewNSG'  -PublicIpAddressName 'myPublicIP' -OpenPort 80,3389 
  Stop the VM:
    > Stop-AzVm -Name 'pwrsdemo' -SecurityGroupName 'mynewNSG'

```
### Azure Resource Manager (ARM)
```
  It is responsible to create resources
  Azure portal            -> Azure Resource Manager -> 
  Azure CLI        -> SDK -> Azure Resource Manager -> } Data Store/Web App/Virtual Machine/Service Management
  Azure PowerShell -> SDK -> Azure Resource Manager ->
  REST Clients            -> Azure Resource Manager -> 
```