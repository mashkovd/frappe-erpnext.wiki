Welcome to the frappe-erpnext wiki!

### Install 
```
apt-install sudo
sudo apt-get update

sudo apt-get install python-dev python-setuptools python-mysqldb python-pip
sudo apt-get update && sudo apt-get -y upgrade
wget https://raw.githubusercontent.com/frappe/bench/master/playbooks/install.py
python install.py --production --user frappe
```
