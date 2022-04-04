# Creating a Certificate Authority
In this lab we used a Rocky Linux distro. 
## Rocky Linux setup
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
## Network Firewall Config
For this lab we will also be using scp to transfer the certificate between systems. Allow port 22 to and from the CA temporarily to allow this transfer.
## CA Config
 

https://www.digitalocean.com/community/tutorials/how-to-set-up-and-configure-a-certificate-authority-ca-on-centos-8

Configure CA

https://www.digitalocean.com/community/tutorials/how-to-set-up-nginx-server-blocks-virtual-hosts-on-ubuntu-16-04

Ningx file to edit

https://phoenixnap.com/kb/install-ssl-certificate-nginx

Nginx edits to make

https://support.securly.com/hc/en-us/articles/360026808753-How-do-I-manually-install-the-Securly-SSL-certificate-on-Windows

Add cert to trusted windows

DNS CNAME because cert didn’t match hostname

SCP to copy certs

Firewall rules to allow port 22 for SCP

For Linux to Windows: Putty’s pscp:

Pscp joseph@172.16.200.12:/home/joseph/easy-rsa/pki/ca.crt
