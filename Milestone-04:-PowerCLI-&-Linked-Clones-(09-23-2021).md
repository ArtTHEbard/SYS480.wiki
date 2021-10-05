## PowerCLI
### Configure Powershell on XUbuntu and install PowerCLI
* Run the following commands:
```
sudo snap install powershell --classic
pwsh
Install-Mpduel VMWare_PowerCLI -Scope CurrentUser
Get-Module VMWare.PowerCLI -ListAvailable
```
* The last command should output the installed packet. 

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m4.08.PNG)
* Run the following command to bypass the CA requirement: `Set-PowerCLIConfiguration -InvalidCertificateAction Ignore`

### Connect VCenter
```
Connect-VIServer -Server vcenter.sjohnson.local 
Enter Admin Account and Password
```
![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m4.09.PNG)
* From here, the VCenter CLI is accessible from XUbuntu.
  * Show VMs: `Get-VM`

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m4.10.PNG)
## Linked Clones
### Create a Base VM folder
* In the VM/Template tab, create a new VM/Template folder called "Base VMs"
* Drag the CentOS VM into it. 

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m4.11.PNG)
### Create Fog Service
* The following commands are used in PowerCLi to create the FOG service:
* Establish Variables:
```
$base_vm = Get-VM -Name CentOS7-2009-base
$base_vm (Verify that it shows VM info)
$snapshot = Get-Snapshot -VM $base_vm -Name "Base"
$snapshot (Verify VM info shows)
Get-VMHost (Verify superx shows up)
$vmhost = Get-VMHost -Name super9.cyber.local
$vmhost | Get-DataStore (Verify all datastores show)
$dstore = Get-DataStore datastore2-super9
```
* Create New VM and configure:
```
$newvm = New-VM -name "Fog" -VM $base_vm -LinkedClone -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $dstore
Network Adapter: $newvm | Get-NetworkAdapter | Set-NetworkAdapter -NetworkName 480-WAN -Confirm:$false
Power on: $newvm | Start-VM
```
* The Activity Log should show the creation and configuration of the FOG machine:

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m4.12.PNG)
