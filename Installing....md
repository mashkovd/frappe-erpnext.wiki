# Welcome to the frappe-erpnext wiki!

### Создание исполняемого файла

* https://forum.ubuntu.ru/index.php?topic=77841.0


1. touch script.sh
2. sudo chmod +x script.sh
3. gedit script.sh


### В файл прописываем команды
```
sudo apt-get update && sudo apt-get upgrade -y
sudo apt-get install python3-setuptools python3-minimal redis-server build-essential -y
sudo usermod -aG sudo frappe
wget https://raw.githubusercontent.com/frappe/bench/master/playbooks/install.py
sudo python3 install.py --production --user frappe --mysql-root-password frappe --admin-password frappe
```

# Запускаем скрипт
./script.sh

При установке на все вопросы отвечаем Yes,
устанавливаем пароли администратора и пароль для MySQL 

ссылки - https://github.com/frappe/frappe/wiki/The-Hitchhiker%27s-Guide-to-Installing-Frappe-on-Linux
https://discuss.erpnext.com/t/how-to-install-erpnext-version-12-on-ubuntu-18-04/51246/32

## Проблема с установкой libssl
https://discuss.erpnext.com/t/ubuntu-16-04-installation-error/52295/18'

https://speedysense.com/install-erpnext-on-ubuntu-18-04-server/
