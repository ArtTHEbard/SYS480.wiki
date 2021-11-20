## Prereqs (11/18/21)
### Deploy FS01
* Use the File server base image as FS01 on the Blue network
* Use the Ansible static dhcp playbook to give the box the IP of 10.0.5.6
* Run the ansible playbook to switch the IP from DHCP to Static
* Confirm Static IP by SSHing into box and running ipconfig /all

### Domain Joiner Playbook (11/18/21)
* My completed playbook can be found [here](https://github.com/ArtTHEbard/SYS480/blob/main/ansible/Playbooks/domain-join.yml).
* I needed to install the ansible.windows collection, using the following command. 
```
ansible-galaxy collection install ansible.windows
```

### WKS Deployment (11/18/21)
* I created a Windows workstation base image:
  * All updates completed
  * VMWare Tools Installed
  * SSH installed
  * Syspreped. 
* I ran my Domain Joiner script, which ran flawlessly on the workstations. 

### Workstation Config Playbook (11/18/21)
* My playbook can be found [here](https://github.com/ArtTHEbard/SYS480/blob/main/ansible/Playbooks/windows-remote-access.yml).
* This was pretty strightforward, requireing a few win_shell executions to change some registry and firewall settings. 

### Windows Software install (11/20/21)
* My playbook can be found here [here](https://github.com/ArtTHEbard/SYS480/blob/main/ansible/Playbooks/win-software.yml).
* I added a gitingnore file to not store .msi files on my GitHub. 


## Catchfalls
### VCenter
* Due to a lack of VMtools on the Windows hosts, my GetIp function was unable to grab the IP of my new boxes, due to VCenter itsefl not having the IP listed. However, this did not interrupt network connectivity. 
### SPELLING
* From Ansible issues to GitHub origin commands, spelling continues to be a thorn in my side.  Progress is being made, but damn is it still annoying. 
### FS Domain Join
* I kept running into an error which read "cannot join domain...the system cannot find the specified file; "reboot_required".
  * SOLVED: I had a spelling error in my inventory file which prevented the placement of the OU variable into my playbook. A single 'r' character to rectify a spelling error fixed this issue. 