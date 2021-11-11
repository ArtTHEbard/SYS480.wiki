### Setting Up a Server Core image
* I used my previous guide from Milestone 2o to accomplish most of the tasks for setting up the base image. 
* I needed to change the user to not expire or have to reset their password:
```
wmic useraccount where “Name=’itechticsuser'” set PasswordExpires=false
```
### Ansible Files
* My updated VYOS inventory files can be found [here](https://github.com/ArtTHEbard/SYS480/blob/main/ansible/inventories/vyos2.yaml).
* My inventory file for Windows can be found [here](https://github.com/ArtTHEbard/SYS480/blob/main/ansible/inventories/windows.yaml).
* My playbook for setting VYOS DHCP leases can be found [here](https://github.com/ArtTHEbard/SYS480/blob/main/ansible/Playbooks/vyos-utils.yml).
* My Playbook for networking Windows can be found [here](https://github.com/ArtTHEbard/SYS480/blob/main/ansible/Playbooks/windows-network.yml).
* My playbook for setting up the Blue9 domain can be found [here](https://github.com/ArtTHEbard/SYS480/blob/main/ansible/Playbooks/windows-domain.yml). 
* My playbook for creating OUs can be found [here](https://github.com/ArtTHEbard/SYS480/blob/main/ansible/Playbooks/create_ou.yml).
* My jinja template can be found [here](https://github.com/ArtTHEbard/SYS480/blob/main/ansible/files/dhcp-to-static.ps1.j2).

### Reflections
> This milestone went VERY smoothly.  My only holdup was learning how to create OUs with ansible, which in the end was not terribly difficult with a little research. 