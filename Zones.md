* set zone zone <zone_name> interface <interface>


* set firewall name <firewall_name> default drop
* set firewall name <firewall_name> enable


* set zone zone <dest_zone> from <start_zone> firewall name <firewall_name>


* set firewall name <firewall_name> rule <rule_no> action accept
* set firewall name <firewall_name> rule <rule_no> destination add <target_ip>
* set firewall name <firewall_name> rule <rule_no> destination port <port_allowing>
* set firewall name <firewall_name> rule <rule_no> protocol <port_protocol> - UDP vs TCP
* set firewall name <firewall_name> rule <rule_no> descr <description>


* set firewall name <firewall_name> rule <rule_no> action accept
* set firewall name <firewall_name> rule <rule_no> state established enable