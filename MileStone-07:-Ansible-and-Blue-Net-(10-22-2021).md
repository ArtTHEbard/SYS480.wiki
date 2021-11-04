## Deliverable Commands
> Using my Script found [here](https://github.com/ArtTHEbard/SYS480/blob/main/code/480utils.ps1), I used the following commands to achieve my Deliverables. 
### D1
```
CreateNetwork -name "Blue9-LAN" -esxi "super9.cyber.local"
```
### D2
```
Create_VM
Used my Defaults and the following inputs:
VM: vyos-base
Name: Blue9-FW
Type: Linked
Adapter1: 480-WAN
Adapter2: Blue9-LAN
```
### D3
```
Power -name "Blue9-FW"
```
### D4
```
Network_Adapter -vm "Blue9-FW"
Network adapter 2
Blue9-LAN
```
### D5 
```
getIP -name "Blue9-FW"
```

## Ansible
### Install
```
sudo apt install ansible sshpass python3-paramiko
```
### Ping
Using my ansible config files and vyos target found [here](https://github.com/ArtTHEbard/SYS480/tree/main/ansible), I used the following commands to use ansible. 
```
 ansible vyos -m ping -i blue1-fw/vyos1.txt --user vyos --ask-pass
```
### Configure Ansible
My playbook and config files can be found [here](https://github.com/ArtTHEbard/SYS480/tree/main/ansible).   The command I used to run the playbook was:
```
ansible-playbook -i inventories/vyos1.txt --user vyos --ask-pass vyos-config.yml
```
###
## Roadblocks
### Powershell
* My biggest Powershell roadblocks were spelling errors, which I ironed out eventually, and improper use of the "-eq" vs "=" language in Powershell. This was a big holdup while I was figuring out how to load default values, but it eventually worked. 
### Ansible
* Spelling and spacing is key in Ansible. I needed to make several edits to correct mistakes in the .yml file before the playbook would work. 
### Other
* I was having an issue when the Vyos linked clone would be coming online with DHCP not enabled and the wrong interfaces. Solved by creating a new base image and using the command:
```
delete interfaces ethernet eth0 hw-id
```