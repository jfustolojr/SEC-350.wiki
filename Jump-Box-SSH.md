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

```type $env:USERPROFILE\.ssh\id_rsa.pub | ssh {IP-ADDRESS-OR-FQDN} "cat >> .ssh/authorized_keys"```