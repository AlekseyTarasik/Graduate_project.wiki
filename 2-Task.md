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

## Installing Jango:



## Installing PostgreSQL:

