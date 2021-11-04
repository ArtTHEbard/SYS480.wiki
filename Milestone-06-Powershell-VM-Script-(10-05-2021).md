## Pre-Req
### Install Microsoft Visual Studio Code
* On Xubuntu-wan
  * `sudo snap install --classic code`
* Link Github
  * Under the Extensions Menu in VSC, search for GitHub and install the extension
  * Clone your Git and authorize using your GitHub account. 
  * Choose a local file location.
  * Push changes to the repo using the arrow buttons in the bottom left. 
* Install Powershell 
  * Under the extensions Menu, search and install powershell. 
  * When A new file is created, select "Select Language", and choose Powershell. 
### Clone VM Powershell script. 
* The file I created can be found [here.](https://github.com/ArtTHEbard/SYS480/blob/main/code/VM_Script.ps1)
* In order to write this script, I had to teach myself the following:
  * Passing variables into and out from functions.
  * Writing functions in Powershell.
  * Powershell logic statements.
  * Writing concise functions.

### Catchfalls 
* Chrome Remote Desktop was having some issues with logging into Xubuntu-Wan.
  * SOLUTION: I had to reinstall the software, and completely log out of Xubunutu-WAN in VSphere. After this happened, CRD worked fine. 
* I encountered an error with the Read-Host function.
  * SOLUTION: I needed to remove the -ForegroundColor value from the Read-Host commands, as it is not a valid flag.