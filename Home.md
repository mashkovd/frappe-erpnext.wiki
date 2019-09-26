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

https://discuss.erpnext.com/t/fresh-install-erpnext-on-ubuntu-16-04-4-lts-failed/36181/28

https://discuss.erpnext.com/t/restore-from-backup-permission-denied/26501/7

bench --site site1.local --force restore /home/frappe/back.sql