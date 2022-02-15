## Extract VyOS's Configuration File
There is a way to accomplish this using scp as long as the port is added to the zone policy. However, an easier route I took was to manually copy it into a text file.

0. If you're working in an environment that doesn't allow you to copy-and-paste between the management workstation and the firewall VM (aka VSphere for our purposes), install Chrome Remote Desktop onto a Window's VM on the network that has SSH access to the firewall.
1. SSH to the firewall via Powershell or Command Prompt.
2. Use ```show config``` to list configuration file.
3. Select what is currently present in the window and right-click.
4. Switch to the text file and paste.
5. Press the space bar to view more data within the config file.
6. Repeat steps 3-5 until there is no new information.

From our lab, see [fw01-config](https://github.com/jfustolojr/SEC-350/blob/main/fw01-config) and [fw-mgmt-config](https://github.com/jfustolojr/SEC-350/blob/main/fw-mgmt-config) for sample configuration files.