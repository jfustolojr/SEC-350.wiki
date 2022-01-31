## Commands to Configure a Graylog Server
### Dependencies
Java
* ```yum install java-<version_number>-openjdk-headless.x86_64```

MongoDB
* Add the following configuration file to /etc/repos.d using ```wget```:
  * [mongodb-org.repo](https://github.com/jfustolojr/SEC-350/blob/main/mongodb-org.repo)
* ```
  yum install mongodb-org
  yum update -y
  ```

Elasticsearch
* ```rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch```
* Add the following configuration file to /etc/repos.d using ```wget```:
  * [elasticsearch.repo](https://github.com/jfustolojr/SEC-350/blob/main/elasticsearch.repo)
* ```yum install elasticsearch```
### Installation
* Edit /etc/elasticsearch/elasticsearch.yml using:
  * ```bash tee -a /etc/elasticsearch/elasticsearch.yml > /dev/null <<EOT
cluster.name: graylog
action.auto_create_index: false
EOT```