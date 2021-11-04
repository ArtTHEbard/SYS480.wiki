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

## CentOS Deployment
### Linked Clones
* Using my 480utils script, I deployed 3 Linked CentOS7 closes using my CentOS base image. THis was created using my default values, except they were assigned to the Blue9-LAN network. 
* I ensures their connection to the DHCP server by checking the DHCP leases in Blue9-FW
  * `show dhcp server leases`
### Ansible Configuration
* I created a Ansible inventory file for Linux systems, found [here](https://github.com/ArtTHEbard/SYS480/blob/main/ansible/inventories/linux.yaml).
  * In order to allow for password-less ssh, I needed to generate a ssh keypair using the following command:
    * `ssh-keygen -t rsa -C "480`
* I created an Ansible playbook, found [here](https://github.com/ArtTHEbard/SYS480/blob/main/ansible/centos-config.yml).
* I created a Jinja template (.j2 file) to rewrite the network file on my Centos devices. This is found [here](https://github.com/ArtTHEbard/SYS480/blob/main/ansible/files/ifcfg.j2).
## Ubuntu Deployment
### Base Configuration
* My first step was to create an Ubuntu Base Image.
* Using the new ISO I grabbed for the Ubuntu Live Server, I created the new vm using these [parameters](https://github.com/ArtTHEbard/SYS480/wiki/Inventory#ubuntuls-base).
  * I configured a deployer user with the same password as my other Linux boxes. 
    * I used the defaults for the install, and chose to install the OpenSSH server. 
  * I ran the baseline script, found [here](https://raw.githubusercontent.com/gmcyber/480share/master/ubuntu-server-sealer.sh), to sysprep the box for cloning. 
    * `chmod +x script.sh`
    * `./script.sh`
### Ansible Configuration
* I made an addition to my linux.yaml file to include my Ubuntu hosts. 
* I used my centos playbook as a reference, and wrote the Ubuntu Playbook found [here](https://github.com/ArtTHEbard/SYS480/blob/main/ansible/ubuntu-config.yml). 
  * I had to change the file paths and network file format. 
## Reflections
### Ansible
* Once again, Ansible spelling errors kicked out my knees multiple times this project. Pouring over config files and really thinking before I type saved me from future hardships. 