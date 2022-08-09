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
   Create a Resource -> Compute -> Virtual Machine
   Availability 
      No infrastructure redundancy required
      Availability Zones
      Virtual Machine Scale Set
      Availability Set
```
      