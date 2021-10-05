## Create Win Server Base Image
* Create a new VM. Config found [here.](https://github.com/ArtTHEbard/SYS480/wiki/Inventory#server19-gui)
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

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m2.02.PNG)
  * Use EST for time. 
### Install VMWare Tools
  * In ESXI, rclick on the server VM, select "Guest OS", and "Install VMware Tools"
  * In the VM, navigate to the VMWare tools DVD Drive, and run "setup64.exe"
  * Use the wizard to install the tools. 

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m2.03.PNG)
### Create a deplorer user
```
$Password = Read-Host -AsSecureString
```
  * Type Password
```
New-LocalUser "NEW_ACCOUNT_NAME" -Password $Password -FullName "USER_FULL_NAME" -Description "DESCRIPTION"
Add-LocalGroupMember -Group "Administrators" -Member "deployer"
```

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m2.04.PNG)
### Install SSH services.
```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\Software\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowershell\v1.0\powershell.exe" -PropertyType String -Force
```
* Remove all unnecessary files:
  * Use the Disk Cleanup tool. 
  * Select all options. In More Options, if there are shadow files to delete, do so. 
### Sysprep VM:
  * Use the SYSprep CLI utility and the cyber.local script
```
wget http://raw.githubusercontent.com/gmcyber/4809share/master/unattend.xml -Outfile C:\unattend.xml
```
* In the CMD Window, ensure that the unattend.xml file is in the C:\ directory. 
* Run the Sysprep command:
```
C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml
```
* If the following error is encountered, restart and try the command again:
![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m2.05.PNG)
* If SYSprep was successful, the following window will appear and the box will soon power off:
![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m2.06.PNG)
* Remove the datastore ISO in ESXI, and take a snapshot Base image. 