## Making a CentOS Base Image
### Pre-Requirements
* CentOS ISO downloaded to Super datastore.
### Configure VM
* Use the loaded CentOS Iso in the VM CD Drive
* Configure VM to match specs found [here.](https://github.com/ArtTHEbard/SYS480/wiki/Inventory#centos-base)
  * Added Configurations
  * Second, 30GB Hard drive.
  * **ALL DRIVES THIN PROVISIONED**
  * Set to VM Network

### Install Summary Configuration
* Once the installation media loads, select "Install CEntOS7"

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m4.04.PNG)
* Allow for the install process to run.
* Once the Install Summary loads, there are a few options to change:

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m4.06.PNG)
  * Under Installation Destination, Choose to install the OS on the 16GB disk, rather than the 30GB.
  * Under Software Selection, select "Infrastructure Server". 
* Select the "Set Root Password" option and set it to desired value. 
* Create a deployer account:
  * Full Name: deployer
  * Username: deployer
  * Password: *********
  * Make user Administrator
  * Confirm and Create. 

### CentOS Cli Configuration
* Use the `nmtui` command, and edit the network connection to "Always Connect"

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m4.07.PNG)
  * `systemctl restart network`
* Run the `yum update  -y` to update all yum packages. Run `yum clean all` to clean the mirrors. 
* Complete the CentOS Sysprep Image
  * `sys-unconfig`
  * The device will power off.

### VSphere Configuration
* Edit the CentOS VM Settings
  * Switch CD drive back to "Client Device"
* Take a snapshot. 