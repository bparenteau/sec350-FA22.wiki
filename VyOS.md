Command for exporting VyOS config: show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"

# Lab 1.1 fw01 Configuration
**_Note: This specific configuration is for this environment and this lab, make sure to change descriptions, interfaces, and addresses to be relevant to where this is being used._**

## Setting Hostname
Log in with the given credentials.  
Type configure and hit enter.  
Enter “set system host-name fw1-braeden”.  
Commit and Save.   
Enter exit until you are met with a login prompt.  
Log back in and make sure the hostname has updated.

## Interface Assignment
Once again, enter configure.  
To show the details of each interface, enter “show interfaces”.  
Check to see if any interfaces are addressed with DHCP. If they are, enter the command “delete interfaces ethernet [interface name] address dhcp.  
Set the interface address with “set interfaces ethernet [interface name] address [address]".  
* For example, the DMZ command would be “set interfaces ethernet eth0 address 10.0.17.112/24”  
Enter commit, save, and exit again.
Repeat this for each interface, giving them the relevant address and subnet mask.  
Make sure to add a description for each interface (once again in configure) with “set interfaces ethernet [interface name] description [network they are connected to]”.  
* For example, the DMZ description command would be “set interfaces ethernet eth0 description SEC350-WAN”  

## Gateway and DNS
Enter configure.  
Enter “set protocols static route 0.0.0.0/0 next-hop 10.0.17.2”.  
Enter “set system name-server 10.0.17.2”.  
Commit, save, and exit.  
Make sure to restart the system before trying to ping!  

## NAT Forwarding
Configure  
Set nat source rule 10 description “NAT FROM DMZ to WAN”  
Set nat source rule 10 outbound-interface eth0  
Set nat source rule 10 source address 172.16.50.0/29  
Set nat source rule 10 translation address masquerade  
Commit  
Save  
_Note: This specific configuration is for this environment and this lab, make sure to change descriptions, interfaces, and addresses to be relevant to where this is being used._
## DNS Forwarding 
Configure  
Set service dns forwarding listen-address 172.16.50.2  
Set service dns forwarding allow-from 172.16.50.0/29  
Commit  
Save  
_Note: This specific configuration is for this environment and this lab, make sure to change descriptions, interfaces, and addresses to be relevant to where this is being used._

#Lab 2.1: Changing VyOS password

Enter Config mode with `configure`  
Use the following format, filling in the proper username and new password:  
> `set system login user [username] authentication plaintext-password [password]`  

Remember to commit and save!  

## Lab 3.2 VyOS Configuration  
set interfaces ethernet eth0 address '10.0.17.121/24'  
set interfaces ethernet eth0 description 'SEC350-WAN'  
set interfaces ethernet eth1 address '172.16.50.2/29'  
set interfaces ethernet eth1 description 'BRAEDEN-DMZ'  
set interfaces ethernet eth2 address '172.16.150.2/24'  
set interfaces ethernet eth2 description 'BRAEDEN-LAN'  
set nat source rule 10 description 'NAT FROM DMZ to WAN'  
set nat source rule 10 outbound-interface 'eth0'  
set nat source rule 10 source address '172.16.50.0/29'  
set nat source rule 10 translation address 'masquerade'  
set nat source rule 20 description 'NAT FROM LAN TO WAN'  
set nat source rule 20 outbound-interface 'eth0'  
set nat source rule 20 source address '172.16.150.0/24'  
set nat source rule 20 translation address 'masquerade'  
set nat source rule 25 description 'NAT FROM MGMT to WAN'  
set nat source rule 25 outbound-interface 'eth0'  
set nat source rule 25 source address '172.16.200.0/28'  
set nat source rule 25 translation address 'masquerade'  
set protocols rip interface eth2  
set protocols rip network '172.16.50.0/29'  
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2  
set service dns forwarding allow-from '172.16.50.0/29'  
set service dns forwarding allow-from '172.16.150.0/24'  
set service dns forwarding listen-address '172.16.50.2'  
set service dns forwarding listen-address '172.16.150.2'  
set service dns forwarding system  
set service ssh listen-address '0.0.0.0'  
set system host-name 'fw1-braeden'  
set system name-server '10.0.17.2'  
set system syslog host 172.16.150.5 facility authpriv  
set system syslog host 172.16.200.10 facility authpriv level 'info'  

## VyOS Configuration as of Assessment Prep
set firewall name DMZ-to-LAN default-action 'drop'  
set firewall name DMZ-to-LAN enable-default-log  
set firewall name DMZ-to-LAN rule 1 action 'accept'  
set firewall name DMZ-to-LAN rule 1 state established 'enable'  
set firewall name DMZ-to-LAN rule 10 action 'accept'  
set firewall name DMZ-to-LAN rule 10 description 'SYSLOG to log01'  
set firewall name DMZ-to-LAN rule 10 destination address '172.16.200.10'  
set firewall name DMZ-to-LAN rule 10 destination port '514'  
set firewall name DMZ-to-LAN rule 10 protocol 'udp'  
set firewall name DMZ-to-LAN rule 15 action 'accept'  
set firewall name DMZ-to-LAN rule 15 description 'wazuh agent to log01'  
set firewall name DMZ-to-LAN rule 15 destination address '172.16.200.10'  
set firewall name DMZ-to-LAN rule 15 destination port '1514'  
set firewall name DMZ-to-LAN rule 15 protocol 'tcp'  
set firewall name DMZ-to-WAN default-action 'drop'  
set firewall name DMZ-to-WAN enable-default-log  
set firewall name DMZ-to-WAN rule 1 action 'accept'  
set firewall name DMZ-to-WAN rule 1 state established 'enable'  
set firewall name LAN-to-DMZ default-action 'drop'  
set firewall name LAN-to-DMZ enable-default-log  
set firewall name LAN-to-DMZ rule 1 action 'accept'  
set firewall name LAN-to-DMZ rule 1 state established 'enable'  
set firewall name LAN-to-DMZ rule 10 action 'accept'  
set firewall name LAN-to-DMZ rule 10 destination address '172.16.50.3'  
set firewall name LAN-to-DMZ rule 10 destination port '80'  
set firewall name LAN-to-DMZ rule 10 protocol 'tcp'  
set firewall name LAN-to-DMZ rule 15 action 'accept'  
set firewall name LAN-to-DMZ rule 15 destination address '172.16.50.3'  
set firewall name LAN-to-DMZ rule 15 destination port '22'  
set firewall name LAN-to-DMZ rule 15 protocol 'tcp'  
set firewall name LAN-to-DMZ rule 15 source address '172.16.150.10'  
set firewall name LAN-to-WAN default-action 'drop'  
set firewall name LAN-to-WAN enable-default-log  
set firewall name LAN-to-WAN rule 1 action 'accept'  
set firewall name WAN-to-DMZ default-action 'drop'  
set firewall name WAN-to-DMZ enable-default-log  
set firewall name WAN-to-DMZ rule 1 action 'accept'  
set firewall name WAN-to-DMZ rule 1 state established 'enable'  
set firewall name WAN-to-DMZ rule 10 action 'accept'  
set firewall name WAN-to-DMZ rule 10 description 'Allow WAN Access to Web01 HTTP'  
set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.3'  
set firewall name WAN-to-DMZ rule 10 destination port '80'  
set firewall name WAN-to-DMZ rule 10 protocol 'tcp'  
set firewall name WAN-to-LAN default-action 'drop'  
set firewall name WAN-to-LAN enable-default-log  
set firewall name WAN-to-LAN rule 1 action 'accept'  
set firewall name WAN-to-LAN rule 1 state established 'enable'  
set interfaces ethernet eth0 address '10.0.17.121/24'  
set interfaces ethernet eth0 description 'SEC350-WAN'  
set interfaces ethernet eth0 hw-id '00:50:56:a1:21:6d'  
set interfaces ethernet eth1 address '172.16.50.2/29'  
set interfaces ethernet eth1 description 'BRAEDEN-DMZ'   
set interfaces ethernet eth1 hw-id '00:50:56:a1:f9:f9'  
set interfaces ethernet eth2 address '172.16.150.2/24'  
set interfaces ethernet eth2 description 'BRAEDEN-LAN'  
set interfaces ethernet eth2 hw-id '00:50:56:a1:fa:ea'  
set interfaces loopback lo  
set nat destination rule 10 description 'HTTP->WEB01'  
set nat destination rule 10 destination port '80'  
set nat destination rule 10 inbound-interface 'eth0'  
set nat destination rule 10 protocol 'tcp'  
set nat destination rule 10 translation address '172.16.50.3'  
set nat destination rule 10 translation port '80'  
set nat source rule 10 description 'NAT FROM DMZ to WAN'  
set nat source rule 10 outbound-interface 'eth0'  
set nat source rule 10 source address '172.16.50.0/29'  
set nat source rule 10 translation address 'masquerade'  
set nat source rule 20 description 'NAT FROM LAN TO WAN'  
set nat source rule 20 outbound-interface 'eth0'  
set nat source rule 20 source address '172.16.150.0/24'  
set nat source rule 20 translation address 'masquerade'  
set nat source rule 25 description 'NAT FROM MGMT to WAN'  
set nat source rule 25 outbound-interface 'eth0'  
set nat source rule 25 source address '172.16.200.0/28'  
set nat source rule 25 translation address 'masquerade'  
set protocols rip interface eth2  
set protocols rip network '172.16.50.0/29'  
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2  
set service dns forwarding allow-from '172.16.50.0/29'  
set service dns forwarding allow-from '172.16.150.0/24'  
set service dns forwarding listen-address '172.16.50.2'  
set service dns forwarding listen-address '172.16.150.2'  
set service dns forwarding system  
set service ssh listen-address '0.0.0.0'  
set system config-management commit-revisions '100'  
set system conntrack modules ftp  
set system conntrack modules h323  
set system conntrack modules nfs  
set system conntrack modules pptp  
set system conntrack modules sip  
set system conntrack modules sqlnet  
set system conntrack modules tftp  
set system console device ttyS0 speed '115200'  
set system host-name 'fw1-braeden'  
set system login user vyos authentication encrypted-password  '$6$BawOg3XH.m37CwJL$tMJKRorNttzG1wqri2j8wYdg4g2dIYVlIYLYfLVig8czDAV0BnLjrWt3/1PoLu3vlxTjh.xNQJTNuI6mQsQA4/'  
set system name-server '10.0.17.2'  
set system ntp server time1.vyos.net  
set system ntp server time2.vyos.net  
set system ntp server time3.vyos.net  
set system syslog global facility all level 'info'  
set system syslog global facility protocols level 'debug'  
set system syslog host 172.16.150.5 facility authpriv  
set system syslog host 172.16.200.10 facility authpriv level 'info'  
set zone-policy zone DMZ from LAN firewall name 'LAN-to-DMZ'  
set zone-policy zone DMZ from WAN firewall name 'WAN-to-DMZ'  
set zone-policy zone DMZ interface 'eth1'  
set zone-policy zone LAN from DMZ firewall name 'DMZ-to-LAN'  
set zone-policy zone LAN from WAN firewall name 'WAN-to-LAN'  
set zone-policy zone LAN interface 'eth2'  
set zone-policy zone WAN from DMZ firewall name 'DMZ-to-WAN'  
set zone-policy zone WAN from LAN firewall name 'LAN-to-WAN'  
set zone-policy zone WAN interface 'eth0'  

## Assessment Configuration
set firewall name DMZ-to-LAN default-action 'drop'  
set firewall name DMZ-to-LAN enable-default-log  
set firewall name DMZ-to-LAN rule 1 action 'accept'  
set firewall name DMZ-to-LAN rule 1 state established 'enable'  
set firewall name DMZ-to-LAN rule 10 action 'accept'  
set firewall name DMZ-to-LAN rule 10 description 'tcp/1514-1515 to log01'  
set firewall name DMZ-to-LAN rule 10 destination address '172.16.200.10'  
set firewall name DMZ-to-LAN rule 10 protocol 'tcp'  
set firewall name DMZ-to-LAN rule 10 source port '1515'  
set firewall name DMZ-to-LAN rule 15 action 'accept'  
set firewall name DMZ-to-LAN rule 15 description 'ping to log01 from jump'  
set firewall name DMZ-to-LAN rule 15 destination address '172.16.200.10'  
set firewall name DMZ-to-LAN rule 15 protocol 'icmp'  
set firewall name DMZ-to-LAN rule 15 source address '172.16.50.4'  
set firewall name DMZ-to-WAN default-action 'drop'  
set firewall name DMZ-to-WAN enable-default-log  
set firewall name DMZ-to-WAN rule 1 action 'accept'  
set firewall name DMZ-to-WAN rule 1 state established 'enable'  
set firewall name DMZ-to-WAN rule 10 action 'accept'  
set firewall name DMZ-to-WAN rule 10 description 'Allow nginx to ping WAN'  
set firewall name DMZ-to-WAN rule 10 protocol 'icmp'  
set firewall name DMZ-to-WAN rule 10 source address '172.16.50.5'  
set firewall name LAN-to-DMZ default-action 'drop'  
set firewall name LAN-to-DMZ enable-default-log  
set firewall name LAN-to-DMZ rule 1 action 'accept'  
set firewall name LAN-to-DMZ rule 1 state established 'enable'  
set firewall name LAN-to-DMZ rule 10 action 'accept'  
set firewall name LAN-to-DMZ rule 10 description 'http to nginx'  
set firewall name LAN-to-DMZ rule 10 destination address '172.16.50.5'  
set firewall name LAN-to-DMZ rule 10 destination port '80'  
set firewall name LAN-to-DMZ rule 10 protocol 'tcp'  
set firewall name LAN-to-DMZ rule 15 action 'accept'  
set firewall name LAN-to-DMZ rule 15 description 'ssh from mgmt01'  
set firewall name LAN-to-DMZ rule 15 destination port '22'  
set firewall name LAN-to-DMZ rule 15 protocol 'tcp'  
set firewall name LAN-to-DMZ rule 15 source address '172.16.150.10'  
set firewall name LAN-to-WAN default-action 'drop'  
set firewall name LAN-to-WAN enable-default-log  
set firewall name LAN-to-WAN rule 1 action 'accept'  
set firewall name WAN-to-DMZ default-action 'drop'  
set firewall name WAN-to-DMZ enable-default-log  
set firewall name WAN-to-DMZ rule 1 action 'accept'  
set firewall name WAN-to-DMZ rule 1 state established 'enable'  
set firewall name WAN-to-DMZ rule 10 action 'accept'  
set firewall name WAN-to-DMZ rule 10 description 'WAN to nginx'  
set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.5'  
set firewall name WAN-to-DMZ rule 10 destination port '80'  
set firewall name WAN-to-DMZ rule 10 protocol 'tcp'  
set firewall name WAN-to-DMZ rule 15 action 'accept'  
set firewall name WAN-to-DMZ rule 15 description 'WAN to jump'  
set firewall name WAN-to-DMZ rule 15 destination address '172.16.50.4'  
set firewall name WAN-to-DMZ rule 15 destination port '22'  
set firewall name WAN-to-DMZ rule 15 protocol 'tcp'  
set firewall name WAN-to-LAN default-action 'drop'  
set firewall name WAN-to-LAN enable-default-log  
set firewall name WAN-to-LAN rule 1 action 'accept'  
set firewall name WAN-to-LAN rule 1 state established 'enable'  
set interfaces ethernet eth0 address '10.0.17.121/24'  
set interfaces ethernet eth0 description 'SEC350-WAN'  
set interfaces ethernet eth1 address '172.16.50.2/29'  
set interfaces ethernet eth1 description 'BRAEDEN-DMZ'  
set interfaces ethernet eth2 address '172.16.150.2/24'  
set interfaces ethernet eth2 description 'BRAEDEN-LAN'  
set nat destination rule 10 description 'HTTP -> NGINX'  
set nat destination rule 10 destination port '80'  
set nat destination rule 10 inbound-interface 'eth0'  
set nat destination rule 10 protocol 'tcp'  
set nat destination rule 10 translation address '172.16.50.5'  
set nat destination rule 10 translation port '80'  
set nat destination rule 15 description 'SSH -> JUMP'  
set nat destination rule 15 destination port '22'  
set nat destination rule 15 inbound-interface 'eth0'  
set nat destination rule 15 protocol 'tcp'  
set nat destination rule 15 translation address '172.16.50.4'  
set nat destination rule 15 translation port '22'  
set nat source rule 10 description 'NAT FROM DMZ to WAN'  
set nat source rule 10 outbound-interface 'eth0'  
set nat source rule 10 source address '172.16.50.0/29'  
set nat source rule 10 translation address 'masquerade'  
set nat source rule 15 description 'NAT FROM LAN to WAN'  
set nat source rule 15 outbound-interface 'eth0'  
set nat source rule 15 source address '172.16.150.0/24'  
set nat source rule 15 translation address 'masquerade'  
set nat source rule 20 description 'NAT FROM MGMT to WAN'  
set nat source rule 20 outbound-interface 'eth0'  
set nat source rule 20 source address '172.16.200.0/28'  
set nat source rule 20 translation address 'masquerade'  
set protocols rip interface eth2  
set protocols rip network '172.16.50.0/29'  
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2  
set service dns forwarding allow-from '172.16.50.0/29'  
set service dns forwarding allow-from '172.16.150.0/24'  
set service dns forwarding listen-address '172.16.50.2'  
set service dns forwarding listen-address '172.16.150.2'  
set service ssh listen-address '0.0.0.0'  
set system host-name 'edge01-braeden'  
set system name-server '10.0.17.2'  
set system syslog host 172.16.200.10 facility authpriv level 'info'  
set zone-policy zone DMZ from LAN firewall name 'LAN-to-DMZ'  
set zone-policy zone DMZ from WAN firewall name 'WAN-to-DMZ'  
set zone-policy zone DMZ interface 'eth1'  
set zone-policy zone LAN from DMZ firewall name 'DMZ-to-LAN'  
set zone-policy zone LAN from WAN firewall name 'WAN-to-LAN'  
set zone-policy zone LAN interface 'eth2'  
set zone-policy zone WAN from DMZ firewall name 'DMZ-to-WAN'  
set zone-policy zone WAN from LAN firewall name 'LAN-to-WAN'  
set zone-policy zone WAN interface 'eth0'  