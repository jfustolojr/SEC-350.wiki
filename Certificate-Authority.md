## Creating a Certificate Authority
In this lab we used a Rocky Linux distro. 
### Rocky Linux setup
* ```sudo nano /etc/sysconfig/network-scripts/ifcfg-eth*```
  * Set/change the following:
```bash
* ONBOOT=yes
* BOOTPROTO=none
* IPADDR=<ip_address>
* PREFIX=<cidr>
* GATEWAY=<default_gateway>
* DNS1=<domain_server_ip>
* DOMAIN=<domain_name>
```
* ```sudo useradd <username>```
  * Use ```sudo passwd <username>``` to change password
  * ```sudo usermod -aG wheel <username>``` to set the user as an administrator
* Change hostname with ```sudo hostname <hostname>```

We also need to set a local firewall rule for secure ssh access:

* ```bash 
  firewall-cmd --permanent --zone=public --add-rich-rule='rule family=”ipv4” source address=”<management_server_ip>” 
  service name=”ssh” accept'
     ```
* ```bash
  firewall-cmd --zone=public --permanent --remove-service=ssh
  ```
* Don't forget to finalize this with ```sudo systemctl restart firewalld```
### Network Firewall Config
For this lab we will also be using scp to transfer the certificate between systems. Allow port 22 to and from the CA temporarily to allow this transfer.
### CA Config
 

