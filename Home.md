Welcome to the idps wiki!

# 1. Instructions
```
./autogen.sh
apt-get -y install libpcre3 libpcre3-dbg libpcre3-dev build-essential autoconf automake libtool libpcap-dev libnet1-dev libyaml-0-2 libyaml-dev zlib1g zlib1g-dev libmagic-dev libcap-ng-dev libjansson-dev pkg-config liblzma-dev liblz4-dev cargo
./configure --enable-nfqueue --prefix=/usr --sysconfdir=/etc --localstatedir=/var
make 
make install-rules
make install-full
```
# 2. Execution
```
suricata -i wlan0 --init-errors-fatal
cat /var/log/suricata/*
```