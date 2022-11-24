## Reference
```
Course Name: AZ-204 Developing Solutions for Microsoft Azure - 2022
Author: Scott Duffy
```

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
```
### Azure Resource Manager (ARM)
```
  It is responsible to create resources
  Azure portal            -> Azure Resource Manager -> 
  Azure CLI        -> SDK -> Azure Resource Manager -> } Data Store/Web App/Virtual Machine/Service Management
  Azure PowerShell -> SDK -> Azure Resource Manager ->
  REST Clients            -> Azure Resource Manager -> 
```
### IAAS/PAAS/SAAS
![IAAS/PAAS/SAAS](https://user-images.githubusercontent.com/31788288/184466935-498baff4-261a-4c71-ad6a-d04a90f21027.png)

### Azure Web App
```
Create Web app by going:
  > Create Resource -> Web App
  Select a Runtime Stack or language like java/.net/php etc
  Select operating system
  Select region where your app will be deployed
  Select App Service plan -> pricing
  Zone Redundancy- Minimum app service plan instance count will be three
  Deployment-
    Enable GitHub Actions to continuously deploy your app
  Monitoring- 
    Enable application insights
  Tags-
    metadata about your application 
  
Two important component of Web App:
  app service plan (serverfarms)
    we can deploy multiple app service(site) in same app service plan
  app service (site)
    go to resource
      Overview:
        URL is shown for the web site
        FTP for deployment and login
        Some insight of the application like http codes, number of req coming/out going etc
      Deployment - Deployment center 
        Continuous deployment 
          github, bitbucket, Local git, azure repos
        Manual deployment
          External git, OneDrive, Dropbox
          FTP also available
      Deployment - Deployment slots
        it is not available for standard plan
        we can create DEV / PPE / PROD environment for app deployment by clicking on add slot
        we can select the DEV / PPE / PROD slot while deployment
        we can move deployment from staging to prod by clicking on swap option 
        we can setup setting based on slots like db url based on env like staging/prod
      Settings - Scale up (app service plan)
          can change the hardware (cpu and memory)
          require a reboot
          no interruption to the service since its a rolling upgrade
      Settings - Scale out (app service plan)
          in basic plan we can manually increase up to 3 instances of the app
          we are going to charged for 3 instaces
          if there are multiple app in same app service plan then all of them will be scaled
          standard plan has autoscale facility
      Settings - TLS/SSL
          not available in basic plan
          we can provide own certificate for own domain setup
          buy certificate
      Settings - backups
          available standard and higher
          periodic snapshot option available
      Settings - Configuration
          application settings
            write configurations like db url based on environments
            can create connection strings
          general settings
            stack: we can change language like .Net to java etc
            platform: 32 bit or 64 bit
            change TLS version
            change http version to be supported
            Debugging: remote debugging can be switched on/off
          default documents
          path mappings
            can manage url path mapping to apps
            we redirect url path to some other url path 
          
Visual Studio Code:
  Create app on Visual studio code
  go to deployment -> web app -> select you app -> azure account
  it will deploy the app directly/automatically
      
        
      
    
```

### Questions:
```
Q: What is the default VM size that Azure wants to use when you create a VM?
A: Standard DS1

```