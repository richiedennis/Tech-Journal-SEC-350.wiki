## Linux
* Setting hostnames in Linux
1. Run command:
2. hostnamectl set-hostname [hostname]
* Creating sudo users in Linux
1. Run commands:
2. adduser [name]
3. usermod -aG sudo [name]
* Assigning static IPs in Linux
1. Click on the Internet icon in the top right corner
2. Select 'Wired Connection 1' and then click the cog symbol for the settings
3. Click on the IPv4 tab and then enter IP information manually.
* Updating firewall in Linux

* Setting up httpd/Apache
* Setting up rsyslog
## VYOS
* Configuring interfaces
1. Check the interfaces with the command 'show interfaces'
2. Delete any interfaces with DHCP with the command 'delete interfaces ethernet [interface] addresss dhcp
3. Set an interface with the command 'set interfaces ethernet [interface] address [ip address/subnet]
4. Set an interface description by 'set interfaces ethernet [interface] description [description]
5. Commit
6. Save
* NAT
* DNS Forwarding