Welcome to the idps wiki!

# 1. Instructions
## 1.1 Installation
https://suricata.readthedocs.io/en/latest/install.html
```
git clone https://github.com/OISF/suricata.git
cd suricata/
git clone https://github.com/OISF/libhtp
./autogen.sh
/configure --prefix=/usr/ --sysconfdir=/etc/ --localstatedir=/var/
make
sudo make install-full
sudo suricata -c /etc/suricata//suricata.yaml -i eth0
```
# Sites
```
https://www.howtoforge.com/tutorial/suricata-with-elk-and-web-front-ends-on-ubuntu-bionic-beaver-1804-lts/
```