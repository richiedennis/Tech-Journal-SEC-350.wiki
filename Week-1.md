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
1. Allow ports through the firewall permanently with the following command 'firewall-cmd --zone=public --add-port=[port/protocol] --permanent
2. Reload the firewall 'firewall-cmd --reload
3. Check the firewall to see the changes 'firewall-cmd --list-all
* Setting up httpd/Apache
1. Install, enable, and start httpd: https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-centos-7
2. Go to the road warrior box and go into the wired connection settings
3. Add a new IPv4 route with the gateway being the IP of the road warrior box
4. Restart the network
* Setting up rsyslog
1. Allow UDP and TCP 514 ports through the firewall permanently with the following command 'firewall-cmd --zone=public --add-port=514/tcp --permanent
2. Reload the firewall 'firewall-cmd --reload
3. Check the firewall to see the changes 'firewall-cmd --list-all
4. On log01 edit the /etc/rsyslog.conf file and uncomment some lines as shown below and then restart the service.
* #Provides UDP syslog reception
* $ModLoad imudp
* $UDPServerRun 514

* #Provides TCP syslog reception
* ModLoad imtcp
* InputTCPServerRun 514
5. On Web01, create the file /etc/rsyslog.d/sec350.conf with the following line and then restart rsyslog
> user.notice @172.16.50.5
6. On log01 tail -f /var/log/messages
7. On Web01 run a logger test like this 'logger -t test TESTFROMWEB01TOLOG01
## VYOS
* Configuring interfaces
1. Check the interfaces with the command 'show interfaces'
2. Delete any interfaces with DHCP with the command 'delete interfaces ethernet [interface] addresss dhcp
3. Set an interface with the command 'set interfaces ethernet [interface] address [ip address/subnet]
4. Set an interface description by 'set interfaces ethernet [interface] description [description]
5. Commit
6. Save
* NAT
1. configure
2. set nat source rule 10 description "Description
3. set nat source rule 10 outbound-interface [interface]
4. set nat source rule 10 source address [address/mask]
5. set nat source rule 10 translation address masquerade
6. commit
7. save
* DNS Forwarding
1. set service dns forwarding listen-address [address]
2. set service dns forwarding allow-from [address/mask]
3. commit
4. save