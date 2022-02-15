## Commands to Configure a VyOS Firewall
### The Basics
After configuring a section of the firewall, or whenever appropriate to save the changes you've made, use the following commands to apply and save the changes:
* ```commit``` - Apply changes
* ```save``` - Save changes so they remain after restarting the firewall
* ```exit``` - It's good practice to exit from the configuration mode once work is complete or before stepping away. Testing is often performed after exiting.
* 
### Default Configuration Changes
* ```set system login user <username> authentication plaintext-password <password>``` - Changes user's password (or makes a new user account if <username> isn't already a user).
* ```set system host-name <hostname>``` - Change username.
### Configuring Interfaces
For each interface you wish to configure perform the following:
* If dhcp is enabled:
  * ```delete interfaces ethernet <interface_name>* address dhcp```
* ```set interfaces ethernet <interface_name>* address <ip_address>/<CIDR>```

It is also good practice that, whenever applicable, a description is added to the interface that's being configured. This can be accomplished with:
* ```set interfaces ethernet <interface_name> description <description>```

\* To find the hostname. Enter ```show interfaces``` after exiting configuration mode.
### NAT Configuration
To configure NAT translation for our segmented networks, use the following commands:
```bash
set nat source rule <number_rule> description <description>
set nat source rule <number_rule> outbound-interface <wan_interface>
set nat source rule <number_rule> source address <address_pool_to_NAT>
set nat source rule <number_rule> translation address masquerade
```
Ensure the <number_rule> remains the same for each command (I used 10 for my lab) and commit and save.
### DNS Service
Enable the DNS service on vyos with the following:
```bash
set service dns forwarding listen-address <listener_ip>
set service dns forwarding allow-from <allowed_subnet_ip>/<cidr>
set service dns forwarding system
```
### Manaual Routing
If you know how to set a manual route, this can be done using:
* ```set protocols static route <*> next-hop <hop_address>```

\* This can be either the address of the interface you wish to route or 0.0.0.0 for all interfaces. Don't forget to include the CIDR notation.
### Routing with RIP
First, ensure that undesired manual routes are removed. Then, follow the following commands:
* ```set protocols rip interface <listen_interface>```
* ```set protocols rip network <advertised_network_address>/<CIDR>```

This will allow any IP coming from the listen_interface to route to the advertised_network.
### SSH
* ```set service ssh listen-address 0.0.0.0``` - Turns on SSH and sets it to listen globally. Change 0.0.0.0 to specify an interface to listen on.

On the client computer (rw01 for our lab), you need to create a public/private keypair to connect automatically instead of login:
* ```ssh-keygen -t rsa``` - Generate the keypair
* ```ssh-copy-id -i <public_key_location> <username>@<ip_address>``` - Connects to the vyos machine via <ip_address> and using one of the vyos' <username> as a login. Adds the public key to the vyos allowed keys.

At this point, you should be able to connect to vyos without logging in.
### Log Collection
The following will collect login attempts and successes and send them to our logging server.
* ```set system syslog host <ip_address> facility authpriv level info``` - The <ip_address> should be your logging server.