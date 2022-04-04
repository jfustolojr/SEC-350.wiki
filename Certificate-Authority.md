# Creating a Certificate Authority
In this lab we used a Rocky Linux distro. 
### Rocky Linux setup
* ```sudo nano /etc/sysconfig/network-scripts/ifcfg-eth*```
  * Set/change the following:
    * ONBOOT=yes
    * BOOTPROTO=none
    * IPADDR=<ip_address>
    * PREFIX=<cidr>