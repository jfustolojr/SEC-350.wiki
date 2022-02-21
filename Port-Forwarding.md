Edit /etc/netplan/00-installer-config.yml:

* dhcp4: false
* Add:
  * addresses:\n - <ip>
  * gateway4: <gateway_ip>
  * nameservers:\n addresses:\n - <dns_ip>
### Port Forwarding w/ Public Key
New user, no password:

* adduser <username> --disabled-password
* As root, log into user with su - <username>
* ssh-keygen -t rsa

* windows key transfer: type $env:USERPROFILE\.ssh\id_rsa.pub | ssh <user>@<jump_ip> "cat >> .ssh/authorized_keys"