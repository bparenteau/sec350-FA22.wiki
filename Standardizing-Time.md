# Linux Systems

To standardize time on Linux systems (and thus provide much more detailed information for time on logs), we need to edit the rsyslog.conf file.  
Use nano (or another text editor of your choosing) to edit /etc/rsyslog.conf. Find the following line in the conf file and comment it out:  
> $ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat  

Remember to restart rsyslog services on the system to make sure the change takes hold. All log files should now have more detailed timestamp information.