## Configure VYOS Firewall VM (480-FW9) 09/02/2021
* Under the Virtual Machines tab, create a new VM. 
  * Configuration settings for VM can be found [here.](https://github.com/ArtTHEbard/SYS480/wiki/Inventory#480-fw9). 
### Initial Installation
* Install the VYOS OS onto the VM using the following commands:
  * Username: vyos, Password: vyos
```
install image
YES
AUTO
sda
Yes
```
  * Continue using defaults until Admin account creation. Create a strong admin password. 
* Once the installation is complete, power off the machine: 
```
poweroff
```
* Take a snapshot of the VM
  * In the VM menu, right-click on the VM and select "Take Snapshot"

### Networking configuration
* Configure Hostname:
```
set system host-name NAME
commit 
save
```
  * The `show system host-name` command should yield: 

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m1.13.PNG)
* Configure the network interfaces using the following commands: 
```
set interfaces ethernet INTER address ADDRESS`
set interfaces INTER description ""
```
  * Eth0 will be set to FOSTER-CYBER-LOCAL
  * Eth1 will be set to 480-WAN
  * Commit and save.
  * The `show interfaces` command should yield:

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m1.09.PNG)
* Set default gateway. 
```
set protocols static route 0.0.0.0/0 next-hop 192.168.3.250
set system name-server 192.168.4.4,5
commit  
save
```
  * The `show protocols` command should yield:

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m1.10.PNG)
* Configure DNS Forwarding for 480-WAN
```
set service dns forwarding listen-address 10.0.17.2
set service dns forwarding allow-from 10.0.17.0/24
set service dns forwarding system`
commit
save
```
  * The `show service` command should yield:

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m1.11.PNG)
* Configure NAT Forwarding
```
set nat source rule 10 source address 10.0.17.0/24
set nat source rule 10 outbound-interface eth0
set nat source rule 10 translation address masquerade
commit 
save
```
  * The `show nat` command should yield:

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m1.12.PNG)

## Configure XUbuntu VM 09/02/2021
* Under the Virtual Machines tab, create a new VM. 
  * Configuration settings for VM can be found [here.](https://github.com/ArtTHEbard/SYS480/wiki/Inventory#xubuntu-wan).
  * Initially connect the Network Adapter to VM Network for updates, then switch to 480-WAN
### Initial Install and Snapshot
* User creation
  * For the snapshot, create a generic user for this VM
    * Username: champuser
    * Password: champuser
* Restart
* Install any updates and install the following packages:
  * git
* Using GIT, clone the following repo:
  * URL: github.com/gmcyber/480share/
* Run the file ubuntu-sealer.sh
```
chmod +x ubuntu-sealer.sh
sudo ./ubuntu-sealer.sh
```
* Once the script runs, power off the VM and take the snapshot
### Ubuntu Configuration
* Create a new names user. 
  * Use the User creation tool and create a new user part of the admin group.

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m1.14.PNG) 
  * Log out of champuser and log in as new admin user.  Remove the champuser. 
* Networking
  * Set a static IP on the VM, and set the gateway
  * In the taskbar, select the Network button, and select "Edit Connections"

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m1.15.PNG)
  * Edit the settings to match the screenshot below. 

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m1.16.PNG)

