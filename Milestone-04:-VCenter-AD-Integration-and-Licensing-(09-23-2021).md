## VCenter Active Directory Integration
### Join VCenter to Domain
* Under the Menu -> Administration -> Single Sign On, select Configuration. 
* Under the Active Directory Domain tab, select "Join Domain"
  * Enter domain information:
    * Domain: sjohnson.local
    * Username: admin user
    * Password: password

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m4.01.PNG)
* Reboot VCenter to apply changes

### Link AD Group to Roles in VCenter
* Access Menu -> Administration -> SSO -> Configuration
  * Under the Identity Source tab, select Add Identity Source
  * The domain info should be populated already. Select add. 
  * Check the bubble and select "Set as Default".

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m4.02.PNG)
* Access Menu -> Administration -> SSO -> Users and Groups.
  * Select the Groups tab, and find the "Administrator" group. 
  * Add a member to this group. 
  * Select the local domain as the Identity source
  * Select Domain Admins as the Group option. 
* Log out, and Log in as the named admin user. 
* ERROR NOTE: Is a SSO error appears, ensure that DNS entries for DC1 are correct and try again. 

### Licensing Devices
* VCenter
  * Right-click on vcenter.sjohnson.local in the Hosts menu, and Select Assign License. 
  * Select new License, and enter the License key. 
  * Select OK. 
  * The license will now appear in the License list. 


* VSphere
  * Right-click on super9.cyber.local in the Hosts menu, and Select assign License. 
  * Select new License, and enter the License key. 
  * Select OK. 
  * The license will now appear in the License list. 

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m4.05.PNG)

## Catchfalls
> This Milestone with really smoothly.  I had no issues configuring the Centos images or deploying them. Getting AD integrated and Vcenter set up also didnt give me any issues. 