## Create Win Server Base Image
* Create a new VM. Config found here. 
* Spin up VM, and select desired configuration options:
  * Default Language
  * Windows Server 2019 Standard (Desktop Exp)
  * Install Windows Only
  * Drive 0
* Once the Admin password screen is reached, use CTL+SHIFT+F3 to access the SysPrep mode. This will boot into Audit mode
* Open a Admin Powershell screen. Use `sconfig` to access the advanced configuration menu. 
  * Ensure that Remote Management is Enabled. 
  * Switch Updates to Manual
  * Install all updates available.
  * Use EST for time. 