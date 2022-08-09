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
```
      