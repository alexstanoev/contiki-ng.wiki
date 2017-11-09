This page describes the steps how to setup Contiki-NG and the tools need to build for the different platforms.
The focus is on Linux as a development environment.
The full environment also works on OSX -- a guide on this will come soon!

If you already have a Linux machine (Ubuntu) where you want to set up Contiki-NG you can skip the first step (VMWare image setup).

## Creating a VMWare image with Ubuntu Desktop 16.04 (optional)
Download Ubuntu Desktop 16.04 64-bit version from [Ubuntu](http://www.ubuntu.com/download/desktop). It is possible to use 32-bit version and it might be easier to find some pre-compiled toolchains and use Cooja on 32-bit systems but 64-bit systems has other advantages such as use of more memory. This guide assumes a 64-bit system.

Create a new VMWare image in VMWare with at least 10 GB disk and select the downloaded Ubuntu Desktop image as start media. For the sake of example, we will use 'user' as username. VMWare should then be able to use easy install to finish installing Ubuntu in the VMWare image.

After the installation is done, update the system to latest version but **do not** upgrade to new release (dist-upgrade).

```bash
sudo apt update
sudo apt upgrade
```

## Install development tools for Contiki-NG
Note: since we set up a user called 'user' in our VMWare image above -- if you are setting up in a
regular linux you need to change the user name to whatever user name you are using.

```bash
sudo apt install build-essential doxygen git curl mg wireshark
sudo apt install lib32z1
sudo apt install cmake autoconf python-serial
sudo usermod -a -G wireshark user
```

Then you will - if you intend to develop or re-configure examples - also need to install
an code/text editor. There are many alternatives so we leave that up to you!


### Install ARM compiler

An ARM compiler is needed to compile for ARM-based platforms such as CC2538DK and _Zoul_. 

```bash
sudo add-apt-repository ppa:team-gcc-arm-embedded/ppa
sudo apt update
sudo apt install srecord gcc-arm-embedded
```

### Install MSP430 compiler

A compiler for MSP430 is needed to use the MSPSim emulator in Cooja. It is possible to install a GCC compiler for MSP430 from the Ubuntu package repository but that version is too old to support the full memory of newer versions of MSP430. Instructions to compile MSP430 GCC 4.7.2 can be found [here](https://github.com/tecip-nes/contiki-tres/wiki/Building-the-latest-version-of-mspgcc). Currently the instructions do not seem to be updated for newer versions of Ubuntu but it is possible to compile in an older version of Ubuntu and copy the binaries.

If there is no need to use the full memory of newer MSP430 CPUs, an older version of MSP430 GCC can be installed from the package repositories.

```bash
sudo apt install gcc-msp430
```

### Installing JN compiler
See the JN page for instruction on setting up the JN compiler:
[Set up JN516x](https://github.com/contiki-ng/contiki-ng/wiki/Platform-jn516x)

### Installing NRF sdk
To get the NRF52dk platform to work you will need to add SDK and programming tools, see
[Platform-nrf52dk](https://github.com/contiki-ng/contiki-ng/wiki/Platform-nrf52dk).

### Install Java for the Cooja network simulator

```bash
sudo apt install default-jdk
sudo apt install ant
```

Cooja needs to have the environment variable `JAVA_HOME` set to work with native Contiki nodes.

```bash
update-alternatives --config java
There is only one alternative in link group java (providing /usr/bin/java): /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/java
Nothing to configure.
```

Set `JAVA_HOME` with the path found above in `.profile`

```bash
mg ~/.profile
```

Add the following line:

```bash
export JAVA_HOME="/usr/lib/jvm/java-8-openjdk-amd64"
```

Save with ctrl-x ctrl-s, exit with ctrl-x ctrl-c.

### Install JTAG software for CC2538 (optional)

Many platforms such as Zolertia Zoul can be programmed via builtin USB but for programming a device using a JTAG dongle, Segger J-Link has been verified to work well with CC2538. The software for Segger J-Link can be downloaded from [Segger](https://www.segger.com/jlink-software.html). Download the installation file for Debian Linux.

```bash
sudo dpkg --install jlink_4.98.5_i386.deb
```

### Install the Copper CoAP user agent for Firefox (optional)

You can access CoAP-based IoT devices by browsing to resource URI's in Firefox, with the help of the **Copper** add-on. NOTE: Copper is compatible with Firefox versions up to 55, but stops functioning once you upgrade to 56 or above. See [the reason](https://github.com/mkovatsc/Copper/issues/29).

The steps below allow you to downgrade Firefox to version 55 and then install Copper in Ubuntu 16.04.

- Search for deb package of Firefox 55

https://www.google.com/search?q=firefox+55.0+16.04+deb

- Remove existing Firefox, download, install version 55 and freeze it from auto upgrade.

```bash
sudo apt-get remove firefox
cd /tmp
wget https://launchpad.net/~ubuntu-mozilla-security/+archive/ubuntu/ppa/+build/13256035/+files/firefox_55.0.2+build1-0ubuntu0.16.04.1_amd64.deb
sudo dpkg -i firefox_55.0.2+build1-0ubuntu0.16.04.1_amd64.deb
sudo apt-mark hold firefox
```

- Start Firefox and install the [Copper add-on](https://addons.mozilla.org/en-US/firefox/addon/copper-270430/). 


## User access to USB
To be able to access the USB without using sudo, the user should be part of the groups `plugdev` and `dialout`.

```bash
sudo usermod -a -G plugdev $USER
sudo usermod -a -G dialout $USER
```

### Improve stability for CC2538

The modem manager might interfere with the USB for CC2538.

1. Edit `/lib/udev/rules.d/77-mm-usb-device-blacklist.rules`

  ```bash
  sudo mg /lib/udev/rules.d/77-mm-usb-device-blacklist.rules
  ```

2. Add the following line

  ```bash
  ATTRS{idVendor}=="0451", ATTRS{idProduct}=="16c8", ENV{ID_MM_DEVICE_IGNORE}="1"
  ```

3. Save with ctrl-x ctrl-s, exit with ctrl-x ctrl-c

### After configuration
Reboot the system after all configurations have been made.

## Clone Contiki-NG

```bash
git clone --recursive https://github.com/contiki-ng/contiki-ng.git
```

If you clone the repository without option `--recursive`, then you can download all submodules with:
```bash
git submodule update --init --recursive
```

## Cleaning up and compressing the VMWare image for distribution
If you did a VMWare image and you would like to get down the disk sizes you can follow the
suggestions below.

### Remove unnecessary packages to free disk space

Some packages are not needed for a development system and can be removed to free disk space.

```bash
sudo apt remove --purge libreoffice*
sudo apt remove --purge shotwell*
sudo apt remove --purge eog totem
sudo apt remove --purge transmission-gtk thunderbird remmina
sudo apt remove --purge usb-creator-gtk
sudo apt remove --purge imagemagick*
sudo apt remove --purge rhythmbox*
sudo apt remove --purge cheese
sudo apt remove --purge gnome-mahjongg gnome-sudoku aisleriot gnome-mines
sudo apt autoremove
sudo apt clean
```