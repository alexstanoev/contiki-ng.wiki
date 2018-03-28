# Instructions

* Install Vagrant from [www.vagrantup.com/downloads](https://www.vagrantup.com/downloads.html)
* Initialize Vagrant image
```bash
cd contiki-ng/tools/vagrant
vagrant up
``` 

* If you get an error "Vagrant failed to initialize at a very early stage", you might need to cleanup your pluging as follows:
```
vagrant plugin expunge --reinstall
```

* Log in to the Vagrant image
```bash
vagrant ssh
``` 
* In case of a Windows host, you may have to convert line endings of the bootstrap.sh script. From the Vagrant shell:
```bash
sudo apt update
sudo apt install dos2unix
dos2unix contiki-ng/tools/vagrant/bootstrap.sh
```
* Install Contiki-NG toolchain. From the Vagrant shell:
```bash
sudo ./contiki-ng/tools/vagrant/bootstrap.sh
```

That's it :)
You have a provisioned Linux box with all the required dependencies to get started with Contiki-NG.
If you want to enable the VirtualBox GUI, edit the Vagrantfile, comment out this section:
```
config.vm.provider "virtualbox" do |vb|
    vb.gui = true
    vb.memory = 1024
end
```
