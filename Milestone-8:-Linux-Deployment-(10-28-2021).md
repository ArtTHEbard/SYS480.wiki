## Network Changes
### 480-Fw9 changes
* Create a static route to Blue9-WAN
  * `set protocols static route 10.0.5.0/24 next-hop 10.0.17.200`
  * `commit`
  * `save`
### Blue9-fw
* Install DHCP server
  * Created a new Ansible inventory file, found [here](https://github.com/ArtTHEbard/SYS480/blob/main/ansible/inventories/vyos2.yaml).
  * Created a new ansible playbook, found [here](https://github.com/ArtTHEbard/SYS480/blob/main/ansible/vyos-blue.yml).
  * I verified the existence of the new DHCP service by running the following on Blue9-FW:
    * `show service`


## Reflections
### Ansible
* Once again, Ansible spelling errors kicked out my knees multiple times this project. Pouring over config files and really thinking before I type saved me from future hardships. 