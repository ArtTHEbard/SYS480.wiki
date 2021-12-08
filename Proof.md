# Milestone 1 09/02/2021
The following commands were used to fulfil the proof requirements. 
| Command | Reason |
|----|-----|
|`whoami`| Prove existence of named admin account |
| `id` | Prove account is part of admin group |
|` hostname` | Prove xubuntu was renamed | 
| `ip a` | Prove xubuntu is on 480-WAN |
|` tracepath -bm 4 champlain.edu `| Prove the VM routing uses the VYOS Router |

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m1.prrof.PNG)
[Proof Video](https://drive.google.com/file/d/1YlAKOWiJu3EyiopgEYky3gSIFjSo9ssg/view?usp=sharing)
# Milestone 2 09/12/2021
The following commands were used to fulfil the proof requirements. 
| Command | Reason |
|----|----|
| ip addr | DNS Client Check |
| nslookup | DNS Client Check |
| ping -c 1 vyos | DNS Client Check |
| nslookup 10.0.17.3 | DNS Client Check |
| nslookup dc1 | DNS Client Check |
| ssh sjohnson-adm@sjohnson@dc1 | SSH Domain Login |
| whoami | Powershell checks on DC1 |
| Get-DnsServerResourceRecord -ZoneName sjohnson.local -RRType A , Format-Table | DNS Forward |
| Get-DnsServerResourceRecord -ZoneName 17.0.10.in-addr.arpa -RRType PTR , Format-Table | DNS Reverse | 
| Get-DHCPServerv4Scope | Check DHCP |
| Remmina -> Dc1 | Check Remmina Install |

[Proof Video](https://drive.google.com/file/d/1VC6jdbZUboU8HtXq8EbF3SjW4NDbUFwz/view?usp=sharing)

# Milestone 3 09/19/2021
Proof the existence of my network VMS running in my new Vsphere and logged into a vsphere admin account. 

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m3.proof.PNG)
[Proof Video](https://drive.google.com/file/d/1sNpsztaDENyq4XpcIP0CWhTUwdaGcXC_/view?usp=sharing)

# Milestone 4 09/23/2021
Proof that VSphere is logged in using a Domain Admin account.

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m4.proof3.PNG)

Commands used to create and configure Fog can be found [here.](https://github.com/ArtTHEbard/SYS480/wiki/Milestone-04:-PowerCLI-&-Linked-Clones-(09-23-2021)#create-fog-service)

Proof showing Fog receiving a DHCP IP address.
![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m4.proof2.PNG)

[Proof Video](https://drive.google.com/file/d/1SZw-MYY3zYHnCusLlhxDJ0sqP_nq6E4h/view?usp=sharing)

# Milestone 5 10/1/2021
Proof showing the FOG Dashboard:
![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m5.proof2.PNG)
Proof showing Images populated from captures in FOG:
![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m5.16.PNG)
Proof showing Image deployment:

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m5.proof.PNG)

[Proof Video](https://drive.google.com/file/d/11yufNiVl4ekfT2oA6kjhKZHIUmckjhys/view?usp=sharing)

# Milestone 6
[Video](https://drive.google.com/file/d/1N0PQn2TLwi_gKBIPMrysvWZ7sl0ULVgb/view?usp=sharing)

# Milestone 7
[Video](https://drive.google.com/file/d/1OzxAHargbTx29W3xUeiY7pX3csf79_bN/view?usp=sharing)

# Milestone 8
### Proof Plan
* Show Static route and DHCP info
* Deploy CentOS
* Deploy Ubuntu
* Run GetIP commands
* Show DHCP Leases
* Run Ansible Playbooks
* Test SSH
* Re-run GetIP commands
* Journal Walkthrough

[Video](https://drive.google.com/file/d/1wDAHXHWSEDLxudvEYJE1iFHBQofen_cT/view?usp=sharing)

# Milestone 9
[Video](https://drive.google.com/file/d/12uD04ipSElttX5t5thKlIKZoqoNFpXiZ/view?usp=sharing)

# Milestone 10
> Plan:
```
Demo should show how you got dc-blueX's MAC address
Show ansible run results of of your vyos statistic mapping
Show an SSH session to 10.0.5.5.
Display ipconfig /all, ensure that you show the DHCP enabled yes line.
Show ansible run results of windows-networking
Show an SSH session to 10.0.5.5 and display of ipconfig /all, ensure that you show there is no longer a dhcp server configured.
Show ansible run results of the windows-domain playbook
SSH into dc-blueX as deployer@bluex@10.0.5.5
run whoami, hostname and ping google.com
Dump the OU's before running of your playbook
Execute your playbook
Dump the OU's showing the addition of the required OU's

Walk through your playbooks, technical documentation and reflection on this milestone in your video.
```
[Proof](https://drive.google.com/file/d/1hjQEz27OHiIfIY8zq0P0lhhmoRIQuRFC/view?usp=sharing)

# Milestone 11
> After modifying vyos static mappings with with ansible, show ipconfig /all on fs01  showing the DHCP server of 10.0.5.2 and the address of 10.0.5.6

![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m11.2.PNG)

> Show the results of your getIP 480Utils function after starting the fs-blue1.

> Run the windows-networking playbook that adjusts fs01 IP to static, make sure to show the successful playbook run as well as your modified inventory file.
![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m11.3.PNG)
[Inventory File](https://github.com/ArtTHEbard/SYS480/blob/main/ansible/inventories/windows.yaml)

> Rerun ipconfig /all on fs01
![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m11.4.PNG)

> Run the playbook, join this server to the domain and place it in the BLUEX/Computers/Servers OU, Show the successful run
![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m11.13.png)

> Run Get-ADComputer on dc-blueX, showing that fs01 is joined and in the correct OU
![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m11.14.png)

> SSH into fs01 using the deployer domain account, issue a hostname and whoami.
![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m11.15.png)

> Show the successful cloner or utility based deployment of one of your workstations
![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m11.5.png)

> Run GetIPs to show that both systems have been started and have received an IP address from your vyos server
![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m11.6.png)

> Show the success run of you domain-joiner playbook
![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m11.7.png)

> Show the successful SSH into one of your windows 10 systems using deployer@blue1@10.0.5.XX
![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m11.8.png)

> SSH into DC1 as deployer@blueX and run a Get-ADComputer to show that workstations are indeed joined and in the correct OU.
![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m11.9.png)

> Show a successful run of windows-remote-access.yml, your playbook should allow only members of the Domain Admins Group for BlueX to login.
![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m11.10.png)
![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m11.11.png)
![](https://github.com/ArtTHEbard/SYS480/blob/main/screens/m11.12.png)

> Show the successful run of your playbook and demonstrate that these software packages are installed on wks1 or 2.

[Proof Video](https://drive.google.com/file/d/1HN2iBRbO005vQU_6Ywd3ZXfmBYvVKwAr/view?usp=sharing)

# Milestone 12
[Video](https://drive.google.com/file/d/13xf8eD7kbuOV27-oSGhBurRBaHdqL_Jo/view?usp=sharing)