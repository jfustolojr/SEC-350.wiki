## Commands to Configure rsyslog Server
### Default Configuration Changes
* ```hostname``` - Change's computer's name.
* ```user add <username>``` - Create new user.
  * ```passwd <username>``` - Adds a password to the new user.
  * ```(sudo) usermod -aG sudoers <username>``` - Allows user to use sudo.
* ```nmtui``` - GUI for configuring network interface settings.
### Firewall access
In order to allow other machines to send the logging server data, we need to add the port that the service will use through the system's firewall.
* ```firewall-cmd --add-port=514/udp --add-port=514/tcp --permanent```
* ```firewall-cmd --reload```
### syslog Server
Make the following configuration changes to the server's config files:
* In /etc/rsyslog.conf, uncomment the following lines (remove the $):
  * ```$ModLoad imudp```
  * ```$UDPServerRun 514```
  * ```$ModLoad imtcp```
  * ```$TCPServerRun 514```
### syslog Clients
In order to send system logs to the log server, we need to create a new config file under /etc/rsyslog.d/ with the following line:
* ```user.notice @<server_ip>```
  * Then restart the service with ```systemctl restart rsyslog```

To include the vyos' authpriv messages, add a second line using:
* ```authpriv.* @<server_ip>```
### Drop-in
Under /etc/rsyslog.d, add the following file to create dynamic names for files as they come in:

[SEC-350 Dynamic Naming Config File](https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf)

This can be accomplished easier using ```wget``` while in the directory.