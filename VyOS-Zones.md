## Configuring a VyOS Firewall Using Zone-Policy
To configure a firewall with only desired ports open, it is good practice to create zones so that you can control the direction of traffic as well.
### Prerequisite
For our weekly labs, we needed to update our version of VyOS due to a logging issue. We updated both VyOS firewalls using version 1.4 on 02/03/2022:
* ```add system image https://s3.amazonaws.com/s3-us.vyos.io/rolling/current/vyos-1.4-rolling-202202030910-amd64.iso``` - Follow all the defaults.

Afterwards, reboot each firewall
### Create a Zone on an Interface
* ```set zone zone <zone_name> interface <interface>```
### Create a Virtual Firewall
* ```set firewall name <firewall_name> default drop```
* ```set firewall name <firewall_name> enable```
### Specify Firewall Direction
* ```set zone zone <dest_zone> from <start_zone> firewall name <firewall_name>```

Remember to create a firewall in both directions!
### Add New Rule to Firewall
1. ```set firewall name <firewall_name> rule <rule_no> action <accept/deny>```
2. ```set firewall name <firewall_name> rule <rule_no> destination add <target_ip>```
3. ```set firewall name <firewall_name> rule <rule_no> destination port <port_allowing>```
4. ```set firewall name <firewall_name> rule <rule_no> protocol <tcp/udp>```
5. ```set firewall name <firewall_name> rule <rule_no> descr <description>```
### Allow Established Connections Through Firewall
While we may only want certain types of traffic to flow one way through the network, if the traffic utilizes TCP we will need to allow already-established connections back into the network to complete the 3-way handshake.
* ```set firewall name <firewall_name> rule <rule_no> action accept```
* ```set firewall name <firewall_name> rule <rule_no> state established enable```