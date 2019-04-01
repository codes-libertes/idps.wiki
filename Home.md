Welcome to the idps wiki!

# 0. Instructions pre-packages
```
apt-get -y install libpcre3 libpcre3-dbg libpcre3-dev build-essential autoconf automake libtool libpcap-dev libnet1-dev libyaml-0-2 libyaml-dev zlib1g zlib1g-dev libmagic-dev libcap-ng-dev libjansson-dev pkg-config liblzma-dev liblz4-dev cargo

sudo echo "deb http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main" | sudo tee /etc/apt/sources.list.d/webupd8team-java.list
sudo echo "deb-src http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main" | sudo  tee -a /etc/apt/sources.list.d/webupd8team-java.list
apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys EEA14886
apt-get update
apt-get install oracle-java8-installer
```
# 1. Instructions Suricata
```
./autogen.sh
./configure --enable-nfqueue --prefix=/usr --sysconfdir=/etc --localstatedir=/var
make 
make install-rules
make install-full
suricata -i wlan0 --init-errors-fatal
cat /var/log/suricata/*
```
# 2. Instructions Logstash
```
curl -L -O https://artifacts.elastic.co/downloads/logstash/logstash-6.1.1.deb
dpkg -i logstash-6.1.1.deb
vim /etc/logstash/logstash.yml
vim /etc/logstash/conf.d/logstash-poller.conf
service logstash status
service logstash start
```
# 3. Instructions Elasticsearch
```
wget --no-check-certificate -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
apt-get install apt-transport-https
echo "deb https://artifacts.elastic.co/packages/6.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-6.x.list
apt-get update
apt-get install elasticsearch
vim /etc/elasticsearch/elasticsearch.yml
service elasticsearch status
service elasticsearch start
journalctl -f
journalctl --unit elasticsearch
http://192.168.1.18:9200
```
# 4. Instructions Kibana
```
apt-get install kibana
vim /etc/kibana/kibana.yml
service kibana status
service kibana start
http://192.168.1.18:5601
```
# 5. Instructions Filebeat
```
curl -L -O https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-6.1.1-amd64.deb
dpkg -i filebeat-6.1.1-amd64.deb
vim /etc/filebeat/filebeat.yml
service filebeat status
service filebeat start
```
# Sites
```
https://www.howtoforge.com/tutorial/suricata-with-elk-and-web-front-ends-on-ubuntu-bionic-beaver-1804-lts/
https://blog.foulquier.info/tutoriels/systeme/installation-elasticsearch-kibana-logstash-et-filebeat
```







