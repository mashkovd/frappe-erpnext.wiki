# Welcome to the frappe-erpnext wiki!

### Создание исполняемого файла

* https://forum.ubuntu.ru/index.php?topic=77841.0


1. touch script.sh
2. sudo chmod +x script.sh
3. gedit script.sh


### В файл прописываем команды
```
sudo apt-get update -y
sudo apt-get install python-dev python-setuptools python-mysqldb python-pip -y
sudo apt-get update && sudo apt-get -y upgrade -y
wget https://raw.githubusercontent.com/frappe/bench/master/playbooks/install.py
sudo python install.py --production --user frappe --mysql-root-password mysqlpa55w00rd --admin-password adminpa55w00rd
```

# Запускаем скрипт
./script.sh

При установке на все вопросы отвечаем Yes,
устанавливаем пароли администратора и пароль для MySQL 

ссылки - https://github.com/frappe/frappe/wiki/The-Hitchhiker%27s-Guide-to-Installing-Frappe-on-Linux

## Проблема с установкой libssl
https://discuss.erpnext.com/t/ubuntu-16-04-installation-error/52295/18'

https://speedysense.com/install-erpnext-on-ubuntu-18-04-server/
