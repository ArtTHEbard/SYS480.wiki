## Deployment Plan
### I am writing a playbook to perform the following:
**1.** Configure a deployed CentOS VM with a static IP, network settings, password-less SSH, and password less sudo for our SSH user. 

**2.** Install Docker and configure the service. 

**3.** Pull down a prepared Docker file from my Github. 

**4.** Store encrypted secret values on the box to use as passwords.

**5.** Run the Docker file to set up Wordpress. 

## Securing Passwords
I really didn't like setting up a Docker file for my database with plaintext password, so I figured out a workaround for it. 
### Ansible-Vault
* On my Xubuntu box, I used Ansible vault to create encrypted passwords:
```
ansible-vault encrypt_string PASSWORD_STRING --ask-vault-pass
```
* This returned me with an encrypted variable, which I dropped into my Inventory file. 
### Ansible Playbook
* Next I created a task in my playbook that would create files on the device called DB_password and dp_root_password. These files would contain the encrypted data blocks, which will be decrypted when the password is entered alongside the running of the playbook using the following syntax:
```
ansible-playbook -i inventories/word.yaml wordpress.yml --ask-pass --ask-vault-pass
```
The variables are decrypted in the playbook and placed on the device. 
### Docker Secrets
* Using the Docker Secrets function, I wrote the secret variables into my docker file in order to avoid writing plain text passwords for the database. 
## Files
### Ansible Files
> [Inventory File](https://github.com/ArtTHEbard/SYS480/blob/main/ansible/inventories/word.yaml)

> [Playbook](https://github.com/ArtTHEbard/SYS480/blob/main/ansible/Playbooks/wordpress.yml)
### Docker Files
> [Docker Compose File](https://github.com/ArtTHEbard/SYS480/blob/main/ansible/files/wordpress.yml) 

## Reflections
> My main problems with this milestone was figuring out what aspects of my service deployment were natively supported by ansible, how to set up those built in function, and how to work around anything that was not built it.  In the end, I had to abandon Centos due to the difficulties getting pip to run on it, which was essential to getting docker to perform properly. 