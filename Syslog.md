# Lab 1.1 Configuration
**_Note: This specific configuration is for this environment and this lab, make sure to change descriptions, interfaces, and addresses to be relevant to where this is being used._**

## Syslog Server (hosted on log01/172.16.50.5)
First, edit the firewall rule to allow tcp and udp on port 514 with “sudo firewall-cmd --permanent --add-port=514/tcp” and “sudo firewall-cmd --permanent --add-port=514/udp”  
Uncomment the following lines in /etc/rsyslog.conf and then reboot the service  
![image](https://user-images.githubusercontent.com/70605672/150391985-0f7d44a0-b8b9-4caa-8744-5a582dce4159.png)

## Syslog Client (hosted on web01/172.16.50.3)
Create the file /etc/rsyslog.d/sec350.conf  
Add the line “user.notice @172.16.50.5”  
Save and exit and restart rsyslog on web01  
Meaning of user.notice line (grabbed from the Lab 1.1 File): ![image](https://user-images.githubusercontent.com/70605672/150392232-efea0e8f-2d4b-4fa5-b576-cc9533c591bc.png)

# Lab 2.1: Authpriv, drop-in file, and VyOS logging  
## Authpriv  
Go into the /etc/rsyslog.d/sec350.conf file on Web01.  
Add the following line under the user.notice line  
> `authpriv.* @172.16.50.5`  

Save the document, exit, and restart the rsyslog service to make sure this takes effect  

## Drop-In File  
Go into the /etc/rsyslog.conf file on Log01 and re-comment the following lines:  
> `$ModLoad imudp`  
> `$UDPServerRun 514`  
> `$ModLoad imtcp`  
> `$InputTCPServerRun 514`  
  
To replace the usage of those lines, cd into /etc/rsyslog.d/ Log01 and run the following command while sudoed:  
> `wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf`  

Restart rsyslog and feel free to run a few tests to make sure things are logging properly now. You will find these logs in `/var/log/remote-syslog/` in directories specific to each system the logs are originating from.  

## VyOS Authorization Logging 
To allow for authentication logs to be sent from fw01 to log01, go into configure and enter the following command:  
> `set systemc syslog host 172.16.50.5 facility authpriv level info`  

Remember to commit and save!