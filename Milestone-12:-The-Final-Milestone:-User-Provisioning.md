## PreReqs
### Ansible
* I updated Ansible to its latest version to circumvent some CSV problems. 
```
sudo apt remove ansible && sudo apt --purge autoremove
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo atp install ansible
```
### Inventory File
* Due to my playbook utilizing localhost functions, I needed to move the ansible shell variable from the all section to the server and workstation sections in my windows.yaml file.
* I also added some domain specific variables to my windows.yaml file. Those changes can be viewed [here](https://github.com/ArtTHEbard/SYS480/blob/main/ansible/inventories/windows.yaml).

## User provisioning 
### Creating the required files
* I wrote my .ps1 file to parse my data set and creat an accounts.csv and a groups.txt files.  That code can be found [here](https://github.com/ArtTHEbard/SYS480/blob/main/ansible/files/passwords.ps1).

### Creating AD Users and Groups. 
* I wrote a playbook to parse the CSV files in loops in order to create new AD users and Groups, as well as add a new domain admin. That code can be found [here](https://github.com/ArtTHEbard/SYS480/blob/main/ansible/Playbooks/user_creation.yml).

### Creating SMB shares
* Created a playbook to install File Services, create file structures, and assign group specific SMB shares to those folder. That playbook can be found here[](https://github.com/ArtTHEbard/SYS480/blob/main/ansible/Playbooks/Create_FileShares.yml).
## Catchfalls
### Ansible
* My biggest issues continues to be spelling errors and inconsistencies in my ansible playbooks and inventories. Thankfully very small fixes. That was about it for this milestone. Very smooth going overall. 
### Windows AD
* I had an issues with Windows AD processing some of my users, seeing that they had special characters in their name. I fixed this by manually purging those entries from my dataset. 
### SMB Shares
* I had an issue with my group names not being recognized for share permissions. I fixed this by removing a unneeded space in my tast, which was breaking everything surprisingly. 