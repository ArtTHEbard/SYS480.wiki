## Prereqs
### Deploy FS01
* Use the File server base image as FS01 on the Blue network
* Use the Ansible static dhcp playbook to give the box the IP of 10.0.5.6
* Run the ansible playbook to switch the IP from DHCP to Static
* Confirm Static IP by SSHing into box and running ipconfig /all
### Domain Joiner Playbook
* My completed playbook can be found [here]().
* I needed to install the ansible.windows collection, using the following command. 
```
ansible-galaxy collection install ansible.windows
```









## Catchfalls
### VCenter
* Due to a lack of VMtools on the Windows hosts, my GetIp function was unable to grab the IP of my new boxes, due to VCenter itsefl not having the IP listed. However, this did not interrupt network connectivity. 
### SPELLING
* From Ansible issues to GitHub origin commands, spelling continues to be a thorn in my side.  Progress is being made, but damn is it still annoying. 