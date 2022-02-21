Edit /etc/netplan/00-installer-config.yml:

* dhcp4: false
* Add:
  * addresses:\n - <ip>
  * gateway4: <gateway_ip>
  * nameservers:\n addresses:\n - <dns_ip>