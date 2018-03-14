# Instructions

* Install Vagrant from [www.vagrantup.com/downloads](www.vagrantup.com/downloads)
* Initialize Vagrant image
```bash
cd contiki-ng/tools/vagrant
vagrant up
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
If you want to enable the VirtualBox GUI, edit the Vagrantfile, comment out the section that contains `vb.gui = true`.
