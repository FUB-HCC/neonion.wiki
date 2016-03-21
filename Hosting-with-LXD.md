## Install LXD
General installation (as root recommend) procedure of LXD  like described in [https://linuxcontainers.org/lxd/getting-started-cli/#ubuntu-desktop-and-ubuntu-server](https://linuxcontainers.org/lxd/getting-started-cli/#ubuntu-desktop-and-ubuntu-server).

```
add-apt-repository -y ppa:ubuntu-lxc/lxd-stable &&
apt-get update &&
apt-get dist-upgrade -y &&
apt-get install -y lxd &&
newgrp lxd &&
lxd init &&
systemctl stop lxc-net &&
systemctl start lxc-net &&
lxc remote add images images.linuxcontainers.org
```

Create a container using a remote image server.

```
lxc init images:ubuntu/trusty/i386 neonion &&
lxc config set neonion boot.autostart true &&
lxc config set neonion limits.memory 2GB &&
lxc start neonion
```
https://help.ubuntu.com/lts/serverguide/lxc.html#lxc-network

## Install neonion

Install system requirements.

```
lxc exec neonion -- /bin/bash
apt-get update &&
apt-get install -y make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev &&
apt-get install -y git node npm software-properties-common &&
apt-get install -y apache2 libapache2-mod-wsgi &&
apt-get install -y python2.7-dev python-pip &&
ln -sf /usr/bin/python2.7 /usr/local/bin/python &&
npm -g install yuglify
```

Setup Apache and install neonion as service.

```
groupadd www-neonion &&
adduser www-data www-neonion &&
mkdir /var/www/neonion &&
git clone https://github.com/FUB-HCC/neonion.git /var/www/neonion/neonion &&
cd /var/www/neonion/neonion &&
pip install -r requirements.txt &&
python manage.py migrate &&
python manage.py loaddata fixtures/* &&
rm /etc/apache2/sites-enabled/000-default.conf &&
wget https://gist.githubusercontent.com/abreitenfeld/494b6be08698cc1d2f2a/raw/b12dc49f6b39263adc441a85aac303aac5d17c85/neonion.conf -P /etc/apache2/sites-available/neonion.conf &&
ln -s /etc/apache2/sites-available/neonion.conf /etc/apache2/sites-enabled/ &&
chgrp -R www-neonion /var/www &&
chmod -R 770 /var/www &&
/etc/init.d/apache2 restart
```

Install [Annotator Store](https://github.com/openannotation/annotator-store.git) as services.
```
git clone https://github.com/openannotation/annotator-store.git /var/www/annotator-store &&
cd /var/www/annotator-store &&
pip install -e .[flask] &&
wget https://gist.githubusercontent.com/abreitenfeld/3d253ab684ca49b29aa6/raw/c140e7e993f940a8476049c514adc3c1385a1778/annotator-store-wsgi.py -P /var/www/annotator-store/wsgi.py &&
cp annotator.cfg.example annotator.cfg &&
wget https://gist.githubusercontent.com/abreitenfeld/2ebc3051002a5a344a92/raw/64962d9dcbd1743e40746bb4269f31cc22fabf16/annotator-store.conf -P /etc/apache2/sites-available/annotator-store.conf &&
ln -s /etc/apache2/sites-available/annotator-store.conf /etc/apache2/sites-enabled/ &&
chgrp -R www-neonion /var/www &&
chmod -R 770 /var/www &&
/etc/init.d/apache2 restart
```

Install Java 8 and ElasticSearch as service according to this [guide](https://www.elastic.co/guide/en/elasticsearch/reference/current/setup-service.html#setup-service).

```
add-apt-repository -y ppa:webupd8team/java &&
apt-get update &&
apt-get -y install oracle-java8-installer &&
wget -qO - https://packages.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add - &&
echo "deb http://packages.elastic.co/elasticsearch/1.7/debian stable main" | sudo tee -a /etc/apt/sources.list.d/elasticsearch-1.7.list &&
apt-get update && 
apt-get install -y elasticsearch &&
update-rc.d elasticsearch defaults 95 10 &&
/etc/init.d/elasticsearch start
```

### Routing
 [Source](https://bitsandslices.wordpress.com/2015/08/18/hands-on-with-linux-containers-and-lxd/)
Get the IP of the neonion container ```lxc info neonion```

```
iptables -t nat -A PREROUTING -p tcp -i eth0 --dport 80 -j DNAT --to-destination 10.0.3.201:80
iptables -A FORWARD -p tcp -d 10.0.3.201 --dport 80 -m state --state NEW,ESTABLISHED,RELATED -j ACCEPT
iptables -t nat -A OUTPUT -p tcp -o lo --dport 80 -j DNAT --to-destination 10.0.3.201:80
```