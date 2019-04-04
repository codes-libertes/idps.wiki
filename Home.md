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
tail -f /var/log/suricata/*
```
# 2. Instructions Filebeat
```
systemctl start filebeat.service
tail -f /var/log/filebeat/*
```
# 3. Instructions Logstash
```
systemctl start logstash.service
tail -f /var/log/logstash/*
```
# 4. Instructions Elasticsearch
```
systemctl start elasticsearch.service
curl http://localhost:9200
```
# 5. Instructions Kibana
## 5.1 Start the daemon
```
systemctl start kibana.service
http://localhost:5601
```
## 5.2 Import the dashboard
Management -> Saved Objects -> Import -> *bashboard.json

# Sites
```
https://www.howtoforge.com/tutorial/suricata-with-elk-and-web-front-ends-on-ubuntu-bionic-beaver-1804-lts/
https://blog.foulquier.info/tutoriels/systeme/installation-elasticsearch-kibana-logstash-et-filebeat
https://github.com/robcowart/synesis_lite_suricata
```







