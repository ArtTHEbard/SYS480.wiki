## Pre-Requisites 
### DC1
* Create Option 066 Rules in DHCP. 
  * In the DHCP manager -> IPv4 -> Scope -> Scope Options, right-click and select "Configure Options"
  * Select options 66 and 67, and fill in the value information according to the FOG installation screen, noted earlier. 

## Creating a Deployable Clone
### Use PowerCLI on XUbuntu to create Base Clone
* Commands used:
```
$vserver="vcenter.sjohnson.local"
Connect-VIServer($vserver)
(LOG IN)
Y
$vm=Get-VM -Name xubuntu-wan
$snapshot = Get-Snapshot -VM $vm -Name "Base"
$vmhost = Get-VMHost -Name "super9.cyber.local"
$ds = Get-Datastore -Name datastore2-super9
$linkedname = "{0}.linked" -f $vm.name
$linkedvm= New-Vm -LinkedClone -Name $linkedname -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds
$newvm = New-VM -Name "xubuntu-20.04-base -VM $linkedvm -VMHost $vmhost -Datastore $ds
```
* Once the New VM is created, take a snapshot of it.
  * `$newvm | new-snapshot -Name "Base"`
* Delete the old Linked VM:
  * `$linkedvm | Remove-VM`

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m5.09.PNG)
### Create New Capture Target
* Use commands found [here](https://github.com/ArtTHEbard/SYS480/wiki/Milestone-04:-PowerCLI-&-Linked-Clones-(09-23-2021)#linked-clones) to create a Linked clone of the new xubuntu-base image. PUT IT ON YOUR 480 WAN NETWORK. 
* Once the capture target is created, Edit Settings -> Vm Options
  * Under Boot options, ensure BIOS is selected, and check Force BIOS Setup.

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m5.10.PNG)
## FOG Web Interface Image Registry
* Log into the FOG Web interface. 
* Select the Images Tab.
### Create New Image
* Select Create New Image
  * Set its name, OS, and select "Multiple Partition Image- Single Disk (Non Resizable)" for Image type

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m5.11.PNG)
### Register VM as Target
  * Boot the Capture Target VM
  * Move to the BIOS Boot Tab. Select Network Boot. 
  * F10 to save and reboot. 
  * As the device boots to the PXE Menu, Select Quick Registration and Inventory.

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m5.12.PNG)
  * After the Process is complete, Power off the Target.
### Create Capture Task
* Under the Hosts Tab, select the Capture button for the newly registered host. 

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m5.13.PNG)
* Select the correct image from the Image dropdown menu. 
* Under the Tasks Tab, select Active Tasks. Ensure that the Capture task is listed. 

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m5.14.PNG)
### Capture Image
* Power on the Capture VM
* Allow the PXIE boot to commence, FOG will capture the image. 

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m5.15.PNG)
* Allow the process to complete. The image should now take a good amount of space on the FOG server. 

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m5.16.PNG)
### Deploy Image
* Configure a new VM to deploy the image to. 
  * New VM Config here. 
* Enter BIOS, and move network boot to top priority. 
* When FOG loads during boot, select "Deploy Image".
  * Log in as Fog user
* Choose image to deploy

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m5.18.PNG)
* Allow for the deployment to finish. 

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m5.proof.PNG)
* Boot the new device. 
* The configured Image will now be deployed. 
## Catchfalls
* When capturing my xubuntu box in Fog, I ran into the following error:
![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m5.error2.PNG)
* The solution to this error was to create a new Linked Clone from the xubuntu Base snapshot, create a new full clone from that Linked Clone, and capture the new Full Clone. 