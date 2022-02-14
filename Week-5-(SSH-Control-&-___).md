### Send SSH Logs to Web01
* ```set service ssh listen-address <listen_ip>``` - Good practice to specify a specific port that firewall SSH access will be limited to.
* ```set service ssh loglevel verbose``` - Enable logging
* ```set system syslog host <log_server_ip> facility kern level debug``` - Allow for log collection to be sent to the log server.
* ```set system syslog host <log_server_ip> format octet-counted``` - Format for logs to be sent.
* ```set system syslog host <log_server_ip> port <port_(1514)>``` - Specify port to send logs.