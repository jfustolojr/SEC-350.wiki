## Commands to Configure a Graylog Server
### Dependencies
Java
* ```yum install java-<version_number>-openjdk-headless.x86_64```

MongoDB
* Add the following configuration file to /etc/repos.d using ```wget```:
  * [mongodb-org.repo](https://github.com/jfustolojr/SEC-350/blob/main/mongodb-org.repo)
* ```yum install mongodb-org```

Elasticsearch
* ```rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch```
* Add the following configuration file to /etc/repos.d using ```wget```:
  * [elasticsearch.repo](https://github.com/jfustolojr/SEC-350/blob/main/elasticsearch.repo)
* ```yum install elasticsearch```
### Other Prep Work
* Edit /etc/elasticsearch/elasticsearch.yml using:
  * ```bash 

       tee -a /etc/elasticsearch/elasticsearch.yml > /dev/null <<EOT
       cluster.name: graylog
       action.auto_create_index: false
       EOT

    ```
* Enable and Start the dependencies above using:
  * ```systemctl daemon-reload```
  * ```systemctl enable <dependency>```
  * ```systemctl start <dependency>```
### Installation
* ```rpm -Uvh https://packages.graylog2.org/repo/packages/graylog-4.2-repository_latest.rpm```
* ```yum install graylog-server graylog-enterprise-plugins graylog-integrations-plugins graylog-enterprise-integrations-plugins```

In order to run graylog and its plugins, modify the config file at /etc/graylog/server/server.conf
* Change ```password_secret``` to a string longer than 64 bits long.
* Change ```root_password_sha2``` to a SHA256 dump of your password
  * Can be accomplished using ```echo -n <password> | sha256sum```
  * Or, a more secure method, ```echo -n ' ' && head -1 </dev/stdin | tr -d '/n' | sha256sum``` and enter your password in the next line
* Change ```http_bind_address``` to ```<log_server_ip>:9000```

Add the following ports to the log server's firewall:
* ```firewall-cmd --add-port=9000/tcp --permanent```
* ```firewall-cmd --add-port=1514/udp --permanent```

### Configure Logging
At this point, you should be able to configure the logging server by opening an http connection to its IP and port 9000.
* Add a logging pool with port 1514 and including the full log message

Finally, change the web server's log config file (/etc/rsyslog.d/sec350.conf) to include ```:1514``` to the IP addresses.