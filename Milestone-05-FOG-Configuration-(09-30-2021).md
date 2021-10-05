## Prerequisites
### Add Pointers to DC1 for FOG
* Guide in [here.](https://github.com/ArtTHEbard/SYS480/wiki/Milestone-02:-Win-Server-AD-&-Services-(09-09-2021)#dns)

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m5.01.PNG)
## Fog Configuration
### VM Config
* Assign IP to 10.0.17.5
* Assign hostname to fog-sjohnson
* Ensure that FOG can ping dc1 using FQDN
* Create admin user sjohnson
### Configure Second Disk
* Verify second disk exists:
  * `fdisk -l`

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m5.02.PNG)
* Create new partition
  * `fdisk /dev/sdb
  * n (New Partition)
  * Select Defaults
  * w (Write Partition)
  * `fdisk -l` should now show new partition

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m5.03.PNG)
* Format new partition
  * `mkfs.ext4 /dev/sdb1`
* Mount partition to directory
  * Create directory /images under root.
  * edit the file `/etc/fstab`
    * Add the line `/dev/sdb1(TAB)/images(TAB)ext4(TAB)defaults(TAB)0 0
  * mount -a
  * /images should now have a "Lost+Found" Folder

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m5.04.PNG)
### Configure FOG
* As unprivileged user
  * Install git
  * `git clone https://github.com/FOGProject/fogproject.git`
![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m5.05.PNG)
* Install FOG
  * Disable SELinux
    * Edit `/etc/selinux/config`
    * Change: SELINUX=permissive
    * Run `setenforce 0`
  * Run the FOG installer
    * `# ./fogproject/bin/installfog.sh`
  * Choose install options based off of the following summary screen. Note the Options lines at the end. 

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m5.06.PNG)
  * Let the installer run.
  * Enter a root password.
* Setup FOG Permissions
  * for the Images directory, issue the following permission commands:
```
chgrp fogproject images/
chmod g+w images/
```
  * Add the following services to your firewall: ftp, https, mountd, mysql, nfs, proxy-dhcp, rpc-bind, tftp.

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m5.07.PNG)
### Fog Web Config
* Browse to `https://10.0.17.5/fog/managment\
  * Select "Install/Upgrade Now"

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m5.08.PNG)
  * Once done, Press Enter back in Fog VM.
  * Wait for the installer to finish. 
* Log into the Fog web interface using the provided username and password
  * Under the Users Menu, select "List all users", select "Fog", and Change the password.
  * Select Update
* Dashboards should be all Green
* Should also be able to browse to the Web interface using FQDN. 