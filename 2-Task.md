Install 2 Virtual machines. First machine for Jango. Second machine for PostgreSQL.

Vagrantfile fot install and configure 2 VM:
```
# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
    config.vm.provision "shell", inline: "echo Django_vm"
    
    config.vm.define "web" do |web|     
        web.vm.box = "debian/buster64"

    end
end

Vagrant.configure("2") do |config|
    config.vm.provision "shell", inline: "echo PostgreSQL_vm"
    
    config.vm.network "private_network", ip: "192.168.56.5"
    config.vm.define "db" do |db|
        db.vm.box = "debian/buster64"

    end
end
```

After creating 2 VMs. I start install software apps.


https://www-vagrantup-com.translate.goog/docs/networking/public_network?_x_tr_sl=en&_x_tr_tl=ru&_x_tr_hl=ru
### Which interface should the network bridge to?
https://stackoverflow.com/questions/33193799/creating-vagrant-public-network-on-windows-pc
https://www.vagrantup.com/docs/networking/public_network



## Installing Jango:
для начала создаём среду для разработки
https://www.digitalocean.com/community/tutorials/how-to-install-python-3-and-set-up-a-programming-environment-on-an-ubuntu-16-04-server
после этого устанавливаем джанго и запускаем сервер
лучший сайт для установки и настройки - https://www.osradar.com/install-django-on-debian-10/



https://www.8host.com/blog/ustanovka-django-v-ubuntu-i-debian/

https://www.digitalocean.com/community/tutorials/how-to-install-django-and-set-up-a-development-environment-on-ubuntu-16-04

https://www.digitalocean.com/community/tutorials/how-to-install-python-3-and-set-up-a-programming-environment-on-an-ubuntu-16-04-server


## Installing PostgreSQL:
https://www.djbook.ru/examples/77/

https://info-comp.ru/install-postgresql-12-on-debian

https://www.digitalocean.com/community/tutorials/how-to-install-postgresql-on-ubuntu-20-04-quickstart-ru

https://www.postgresql.org/download/linux/ubuntu/

https://www.postgresql.org/docs/current/ssl-tcp.html

https://wiki.enchtex.info/tools/console/scp


### Others useful links:
https://losst.ru/kak-uznat-ip-adres-linux

### Mistakes
1) install psycopg2
https://yandex.by/search/?text=Command+%22python+setup.py+egg_info%22+failed+with+error+code+1+in+%2Ftmp%2Fpip-install-8g3w1u88%2Fpsycopg2%2F&rdrnd=30893&lr=157&redircnt=1640075818.1

useful lines:
A) System Install
```
sudo python3 -m pip install -U pip
sudo python3 -m pip install -U setuptools
```

B) Virtual Env / Pipenv (Within the venv)
```
pip3 install -U pip
pip3 install -U setuptools
pip3 install jupyterlab
```

2) https://rtfm.co.ua/linux-setlocale-lc_all-cannot-change-locale-en_us-utf8-i-kirilica/
*

sudo apt install python3-psycopg2
* 


https://www.postgresql.org/docs/current/ssl-tcp.html

https://postgrespro.ru/docs/postgresql/10/ssl-tcp

https://www.digitalocean.com/community/questions/how-to-connect-managed-database-postgres-with-ssl-mode-varify-full-in-django-app

https://wiki.enchtex.info/tools/console/scp