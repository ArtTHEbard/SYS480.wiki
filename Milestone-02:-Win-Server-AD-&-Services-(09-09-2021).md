## Initial VM Configuration
* Change Network Segment to 480-WAN
* Give IP of 10.0.17.4/24
* Change Hostname to dc1
* Gateway an DNS set to 10.0.17.2 for now. 
## Server Services Configuration
Perform the rest of the configuration remotely from Xubuntu-wan
* Log in to DC1 using SSH. Use the deployer account created earlier.
***
### ADDS
```
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName final.local
```
* Enter a SafeMode password
* Continue through the installation options. 
* Restart the Machine
* Test Domain Install with `Get-ADDomain`
  * Expected result:
***
### Domain Admin Account
* Create a domain admin user to replace the local deplorer account in the configuration process. 
```
New-ADUser -Name [Username] -AccountPassword(Read-Host -AsSecureString AccountPassword) -PassThru | Enable-ADAccount
Add-ADGroupMember -Identity "Domain ADmins" -Members [Username]
```
* Verify the user's creation with the following command:
```
Get-ADGroupMember -Identity "Domain Admins"
```
* Switch to this account for the rest of the configuration. 
***
### DNS
```
Install-WindowsFeature DNS -IncludeManagementTools
```
* Configure DNS zones and forwarder:
```
Add-DnsServerPrimaryZone -NetworkID 10.0.17.0/24 -ZoneFile “17.0.10.in-addr.arpa.dns”
Add-DnsServerForwarder -IPAddress 8.8.8.8 -PassThru
```
* Test DNS Server
```
Test-DnsServer -IPAddress 10.0.17.3 -ZoneName "sjohnson.local"
```
* Add DNS A Records:
```
Add-DnsServerResourceRecordA -Name "vcenter" -ZoneName "sjohnson.local" -AllowUpdateAny -IPv4Address "172.18.99.23"
```
* Add DNS PTR Records:
```
Add-DnsServerResourceRecordPtr -Name "vcenter" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -AgeRecord -PtrDomainName "vcenter.sjohnson.local"
```
***
### Enable Remote Desktop
```
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```
***
### DHCP
```
Install-WindowsFeature DHCP -IncludeManagementTools
netsh dhcp add securitygroups
restart-service dhcpserver
```
* Add DHCP Scope
```
Add-DHCPServerv4Scope -Name “DHCP SCope” -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active
```
* Authorize the Domain DHCP Server
```
Set-DHCPServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain sjohnson.local -DnsServer 10.0.17.4 -Router 10.0.17.2
```
* Add DHCP Server to DC
```
Add-DhcpServerInDC -DnsName corp.momco.com -IpAddress 192.168.64.2
```
***
### Testing DNS
* In order to get DNS to work on Xubuntu, do the following:
  * In the IPv4 settings, change the DNS IP to DC1 and the search domain to sjohnson.local
  * in the CLI, issue the command `systemd-resolve --flush-caches`
* Remote to Windows
  * Install Remmina: `sudo apt install remmina`
  * Open Remmina and create a new connection:
    * server: dc1-sjohnson
    * Username: sjohnson-adm
    * Domain: sjohnson.local