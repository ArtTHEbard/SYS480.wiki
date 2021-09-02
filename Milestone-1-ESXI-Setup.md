### IPMI Connection and ESXI Installation
* Connect to IPMI using https://super-ipmi9.cyber.local/ . Log in with provided Credentials. 
* Under the "Virtual Media" tab, enter the mounting information for the VMware Installer file.
  * 480 ISO Info
    * Host: rackstation
    * Path to Image: \ISOS\F21\IMAGENAME
    * samuel.johnson01@cyber
    * Password: My Password
* One the ISO is mounted, power cycle the server and enter the Boot menu using the HTML5 Remote control option under the "Remote control tab"
* Select UEFI: Virtual CDROM as the boot device. Hit Enter
* Once the ESXI Installer is done loading, press Enter and F11 to accept the T&C. 
* Select the desired disk to install ESXI on, and select ok to overwrite the disk. 
* Provide a secure Root Password. Select F11 to finalize the installation. 
* Remove the installation media from the "Virtual Media" Tab before rebooting the server. 
### Configure ESXI for Remote Connection
* 
