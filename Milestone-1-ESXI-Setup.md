## IPMI Connection and ESXI Installation
* Connect to IPMI using https://super-ipmi9.cyber.local/ . Log in with provided Credentials. 
* Under the "Virtual Media" tab, enter the mounting information for the VMware Installer file.
  * 480 ISO Info
    * Host: rackstation
    * Path to Image: \ISOS\F21\IMAGENAME
    * samuel.johnson01@cyber
    * Password: My Password

![](https://github.com/ArtTHEbard/SYS480/blob/main/M1.1.PNG)
* One the ISO is mounted, power cycle the server and enter the Boot menu using the HTML5 Remote control option under the "Remote control tab"
* Select UEFI: Virtual CDROM as the boot device. Hit Enter
* Once the ESXI Installer is done loading, press Enter and F11 to accept the T&C. 
* Select the desired disk to install ESXI on, and select ok to overwrite the disk. 

![](https://github.com/ArtTHEbard/SYS480/blob/main/M1.2.PNG)
* Provide a secure Root Password. Select F11 to finalize the installation. 
* Remove the installation media from the "Virtual Media" Tab before rebooting the server. 

![](https://github.com/ArtTHEbard/SYS480/blob/main/M1.3.PNG)
### Configure ESXI and setup Remote Connection
* Log into ESXI using F2
* Under the Network Adapters tba, ensure that your connected VNmic is the once selected for configuration.
* Under the IPv4 Configuration tba, use the SPACE key to select "Set Static IP". Enter your IP info below. 

![](https://github.com/ArtTHEbard/SYS480/blob/main/M1.4.PNG)
* Under the DNS Configuration, select "Use the following..." and verify the DNS info. 

![](https://github.com/ArtTHEbard/SYS480/blob/main/m1.5.PNG)
* Rename server and verify DNS suffix is correct. 
### ESXI Provisioning.
* Browse to ESXI using https://super9.cyber.local
* Under the storage tab, rename the datastore for organization.
* Create a new store by selecting "New datastore". Click Next. Name the store under pre-existing naming conventions. 
* Select Full Disk, and VFMS6 for the options. Confirm the disk creation. 
* Select the new datastore, and use the Browse tool. Next, create a new directory for ISO files. 

![](https://github.com/ArtTHEbard/SYS480/blob/main/m1.6.PNG)
### Uploading ISO Files
* ISO PAth: \\rackstaion.cyber.local\ISOS\FY21\
* ISOs pulled:
  * VYOS
  * XUbuntu. 

![](https://github.com/ArtTHEbard/SYS480/blob/main/m1.7.PNG)
### Virtual Networking
* In the Networking Tab, create a new virtual switch. 
  * Name: 480-Wan
  * No need for an Uplink
* Create a new Port Group
  * Connect the new port group to the new virtual switch

![](https://github.com/ArtTHEbard/SYS480/blob/main/m1.8.PNG)
## Configure VYOS Firewall VM (480-FW9)
* Under the Virtual Machines tab, create a new VM. 
  * Configuration for VM can be found [here.](https://github.com/ArtTHEbard/SYS480/wiki/Inventory#480-fw9). 
### Initial Installation
* Install the VYOS OS onto the VM using the following commands:
  * Username: vyos, Password: vyos
  * `install image`
  * `YES`
  * `AUTO`
  * `sda`
  * `Yes`
  * Continue using defaults until Admin account creation. Create a strong admin password. 
* Once the installation is complete, power off the machine: 
  * `poweroff`
* Take a snapshot of the VM
  * In the VM menu, right-click on the VM and select "Take Snapshot"
### Networking configuration
