## Syncing Timezones for Logging
Below shows the configuration file changes for each machine to have a uniform timestamp for logs sent to the logging server.
### Workstation
Edit /etc/rsyslog.conf and uncomment:
```bash $ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat```
### Vyos
This is actually already done be default! No need to change anything yet!
### Web Server
Edit /etc/rsyslog.conf and uncomment:
```bash $ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat```
### Logging Server
Edit /etc/rsyslog.conf and uncomment:
```bash $ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat```
