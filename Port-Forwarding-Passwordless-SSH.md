## Jump box Setup
### Initial configuration
Edit /etc/netplan/00-installer-config.yml. Under the interface you are configuring:
* Change:
  * ```dhcp4: true``` to ```dhcp4: false```
* Add:
  * ```bash
    addresses: 
      - <ip>
    ```
  * ```bash
    gateway4: <gateway_ip>
    ```
  * ```bash
    nameservers:
      addresses:
        - <dns_ip>
    ```


## Firewall Changes
### Port Forwarding
For public services attempting to reach the DMZ, we can set port forwarding to direct traffic from the WAN interface on our firewall to the appropriate box in the DMZ.

* ```set nat destination rule <rule_num> descr <description>```
* ```set nat destination rule <rule_num> dest port <source_port>```
* ```set nat destination rule <rule_num> inbound-int <wan_interface>```
* ```set nat destination rule <rule_num> protocol <tcp/udp>```
* ```set nat destination rule <rule_num> translation add <destination_ip>```
* ```set nat destination rule <rule_num> translation port <destination_port>``` - Likely, this will be the same as the source port.

If not already configured, remember to allow established connections back to the WAN (if appropriate).