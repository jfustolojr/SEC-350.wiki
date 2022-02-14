### Send SSH Logs to Web01
* ```set service ssh listen-address <listen_ip>``` - Good practice to specify a specific port that firewall SSH access will be limited to.
* ```set service ssh loglevel verbose``` - Enable logging
* ```set system syslog host <log_server_ip> facility kern level debug``` - Allow for log collection to be sent to the log server.
* ```set system syslog host <log_server_ip> format octet-counted``` - Format for logs to be sent.
* ```set system syslog host <log_server_ip> port <port_(1514)>``` - Specify port to send logs.
### Sync Windows Server Time
* ```w32tm /config /syncfromflags:manual /manualpeerlist:pool.ntp.org``` - Grab newest config file from pool.ntp.org.
* ```net stop w32time``` - Stop the service (we're restarting).
* ```net start w32time``` - Restart the service.
* ```w32tm /resync``` - Sync time.
* ```w32tm /query /source``` - Ensure that the source of the current time is pool.ntp.org.
### Configure Active Directory on Windows Server
* ```Add-WindowsFeature AD-Domain-Services``` - Install Active Directory
* ```Install-ADDSForest -DomainName <domain> -InstallDNS``` - Set this server as a domain controller, set the domain name, and install DNS.