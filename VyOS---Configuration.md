## Commands to Configure a VyOS Firewall
### The Basics
After configuring a section of the firewall, or whenever appropriate to save the changes you've made, use the following commands to apply and save the changes:
* ```commit``` - Apply changes
* ```save``` - Save changes so they remain after restarting the firewall
* ```exit``` - It's good practice to exit from the configuration mode once work is complete or before stepping away. Testing is often performed after exiting.
* 
### Default Configuration Changes
* ```set system login user <username> authentication plaintext-password <password>```
  * If you wish to set the user as an administrator, copy the command through ```<username>``` and add ```level admin```
* ```set system host-name <hostname>```
### Configuring Interfaces
For each interface you wish to configure perform the following:
* If dhcp is enabled:
  * ```delete interfaces ethernet <interface_name>* address dhcp```
* ```set interfaces ethernet <interface_name>* address <ip_address>/<CIDR>```

It is also good practice that, whenever applicable, a description is added to the interface that's being configured. This can be accomplished with:
* ```set interfaces ethernet <interface_name> description <description>```

\* To find the hostname. Enter ```show interfaces``` after exiting configuration mode.
### Manaual Routing
If you know how to set a manual route, this can be done using:
* ```set protocols static route <*> next-hop <hop_address>```

\* This can be either the address of the interface you wish to route or 0.0.0.0 for all interfaces. Don't forget to include the CIDR notation.
