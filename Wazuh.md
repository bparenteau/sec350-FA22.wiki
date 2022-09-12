#Lab 2.2: Wazuh Install and Configuration

##Installation process 
On log01, run the following command:  
> `curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a`  

Additionally, add the following ports to your firewall using the listed firewall-cmd command:  
> `firewall-cmd --add-port[number]/[type] --permanent`  
> `1515/tcp`  
> `1514/tcp`  
> `514/tcp`  
> `514/udp`  
> `55000/tcp`  
> `443/tcp`  

Make sure to systemctl enable **BOTH** wazuh-indexer and wazuh-dashboard
**NOTE:** when accessing Wazuh from a browser, make sure you add https:// before the address or it will not connect

## Web01 Agent Setup  
Through the Wazuh dashboard, create an agent with the following config:  
> `Redhat/CentOS`  
> `CentOS 6 or higher`  
> `x86_64`  
> `172.16.150.5 (change this address if it's different for your environment)`  
> `default`  

Run the given command on the Web01 server and start/enable the Wazuh agent with systemctl on it to start collecting logs