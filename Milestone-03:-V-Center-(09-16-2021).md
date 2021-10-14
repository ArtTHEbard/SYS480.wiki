## Requirements
* VCenter ISO downloaded to datastore
* Milestone 1 & 2 completed
* A/PTR Records for Vcenter01

## Vcenter Configuration
### In Xubuntu-Wan
* Edit the following settings in the ESXI Config for Xubuntu:
  * In the CD Drive, select, "Connected" and input the VCenter ISO
* On the XUbuntu Desktop, right click the disk icon and select "Mount"

![](https://github.com/ArtTHEbard/SYS480/blob/main/m3.01.PNG)
* In CLI, navigate to `/media/sj/VMware VCSA/vcsa-ui-installer/lib64` and run the `installer` file. 
* This will open the Vcenter installer.

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m3.02.PNG)
### VCenter installer
* Select `Install` and accept the terms.
* For ESXI Host, input the super hostname, or IP, assigned to you. 

* Enter username and password. 
* Rename the VM Name, and set a root password. 
* Stay with Tiny deployment, with Default storage size. 
* Place on the larger datastore with thin disk. 
* Set Network information as follows:
  * FQDN: vcenter.sjohnson.local
  * IP: 10.0.17.3
  * Subnet: 24
  * GAteway: 10.0.17.2
  * DNS: 10.0.17.4
* Confirm and Finish

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m3.03.PNG)

### vCenter Deployment
* Continue, Next
* For Time Sync, select NTP server at pool.ntp.org
* Disable SSH
* SSO Configuration
  * Domain Name: vsphere.local
  * Enter a password
* Do not join the Customer Experience program.
* Check parameters against [this.](https://github.com/ArtTHEbard/SYS480/wiki/Inventory#vcenter)

### vCenter Configuration
* Navigate to the provided getting started page.
* Log in using the created administrator account. 

* Create a new datacenter. Call it sjohnson.local

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m3.05.PNG)
* Create new Host.
  * Enter root account details for the esxi
  * Accept defaults and create. 
* All of our VMs now should be visible. 

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m3.06.PNG)

### Catchfalls
* For some reason, the FQDN for super9 did not work, but the IP did. 
  * SOLUTION: In DC1 DNS, under forwarders, ensure that the Champlain DNS is higher priority that Google DNS.
![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m3.catch.PNG)