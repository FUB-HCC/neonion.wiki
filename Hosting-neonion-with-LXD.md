## Install LXD
General installation procedure of LXD  like described in [https://linuxcontainers.org/lxd/getting-started-cli/#ubuntu-desktop-and-ubuntu-server](https://linuxcontainers.org/lxd/getting-started-cli/#ubuntu-desktop-and-ubuntu-server).

```
add-apt-repository ppa:ubuntu-lxc/lxd-stable
apt-get update
apt-get dist-upgrade
apt-get install lxd

newgrp lxd
sudo lxd init
```
Create a container using a remote image server.

```
lxc remote add images images.linuxcontainers.org
lxc launch images:ubuntu/trusty/i386 neonion
lxc config set neonion limits.memory 2GB
lxc restart neonion
```

If you are using LXD inside of a virtual machine with NAT or bridged network enabeld an error may occur on starting the container. In that case restart lxc-net service.

```
sudo systemctl stop lxc-net
sudo systemctl start lxc-net
```
https://help.ubuntu.com/lts/serverguide/lxc.html#lxc-network


## Install neonion

Install system requirements.

```
lxc exec neonion -- /bin/bash
apt-get update
apt-get install -y make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev
apt-get install -y git software-properties-common
apt-get install -y python2.7-dev python-pip
ln -sf /usr/bin/python2.7 /usr/local/bin/python
```

Install Java for ElasticSearch

```
add-apt-repository -y ppa:webupd8team/java
apt-get update
apt-get -y install oracle-java8-installer
```

Install ElasticSearch as service according to this [guide](https://www.elastic.co/guide/en/elasticsearch/reference/current/setup-service.html#setup-service).

```
wget -qO - https://packages.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
echo "deb http://packages.elastic.co/elasticsearch/2.x/debian stable main" | sudo tee -a /etc/apt/sources.list.d/elasticsearch-2.x.list
sudo apt-get update && sudo apt-get install elasticsearch
update-rc.d elasticsearch defaults 95 10
/etc/init.d/elasticsearch start
```

Clone neonion and [AnnotatorStore](https://github.com/openannotation/annotator-store.git) from GitHub and prepare them.

```
mkdir /var/www 
cd /var/www
git clone https://github.molgen.mpg.de/GMPG/neonion.git
cd neonion
pip install -r neonion/requirements.txt
python manage.py migrate
python manage.py loaddata fixtures/*

cd /var/www
git clone https://github.com/openannotation/annotator-store.git
cd annotator-store
pip install -e .[flask]
cp annotator.cfg.example annotator.cfg
```

Install neonion and AnnotatorStore as service

```
TODO
```
