We recommend using the Contiki-NG Docker image for easy setup of a consistent development environment: [doc:docker].

Alternatively, you can install the toolchains natively on your system.
This page describes how to do so, for a Linux development environment.
The full environment also works on OSX -- a guide on this will come soon!

## Install development tools for Contiki-NG

Start by installing some necessary packages:
```bash
$ sudo apt update
$ sudo apt install build-essential doxygen git curl wireshark python-serial
```

While installing Wireshark, select enable the feature that lets non-superuser capture packets (select "yes").
Now add yourself to the `wireshark` group:
```bash
$ sudo usermod -a -G wireshark <user>
```

Then you will - if you intend to develop or re-configure examples - also need to install
an code/text editor. There are many alternatives so we leave that up to you!


### Install ARM compiler

An ARM compiler is needed to compile for ARM-based platforms such as CC2538DK and _Zoul_. 

```bash
$ sudo add-apt-repository ppa:team-gcc-arm-embedded/ppa
$ sudo apt update
$ sudo apt install srecord gcc-arm-embedded
```

### Install MSP430 compiler

A compiler for MSP430 is needed to use the MSPSim emulator in Cooja. It is possible to install a GCC compiler for MSP430 from the Ubuntu package repository but that version is too old to support the full memory of newer versions of MSP430. The preferred version of MSP430 gcc is 4.7.2. Instructions to compile MSP430 GCC 4.7.2 can be found [here](https://github.com/tecip-nes/contiki-tres/wiki/Building-the-latest-version-of-mspgcc). Currently the instructions do not seem to be updated for newer versions of Ubuntu but it is possible to compile in an older version of Ubuntu and copy the binaries. Binaries for 32-bit Ubuntu can be downloaded and installed following [this script](https://github.com/contiki-ng/contiki-ng/blob/develop/.travis.yml#L24).

If there is no need to use the full memory of newer MSP430 CPUs, an older version of MSP430 GCC can be installed from the package repositories:
```bash
$ sudo apt install gcc-msp430
```

### Installing JN compiler
See the JN page for instruction on setting up the JN compiler:
[Set up JN516x](https://github.com/contiki-ng/contiki-ng/wiki/Platform-jn516x)

### Installing NRF sdk
To get the NRF52dk platform to work you will need to add SDK and programming tools, see
[Platform-nrf52dk](https://github.com/contiki-ng/contiki-ng/wiki/Platform-nrf52dk).

### Install Java for the Cooja network simulator

```bash
$ sudo apt install default-jdk ant
```

Cooja needs to have the environment variable `JAVA_HOME` set to work with native Contiki nodes.

```bash
$ update-alternatives --config java
There is only one alternative in link group java (providing /usr/bin/java): /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/java
Nothing to configure.
```

Set `JAVA_HOME` with the path found above in `.profile`:
```bash
$ echo 'export JAVA_HOME="/usr/lib/jvm/default-java"' > ~/.profile
```

Save with ctrl-x ctrl-s, exit with ctrl-x ctrl-c.

### Install JTAG software for CC2538 (optional)

Many platforms such as Zolertia Zoul can be programmed via builtin USB but for programming a device using a JTAG dongle, Segger J-Link has been verified to work well with CC2538. The software for Segger J-Link can be downloaded from [Segger](https://www.segger.com/jlink-software.html). Download the installation file for Debian Linux.

```bash
$ sudo dpkg --install jlink_4.98.5_i386.deb
```

### Install the Copper CoAP user agent for Firefox (optional)

You can access CoAP-based IoT devices by browsing to resource URI's in Firefox, with the help of the **Copper** add-on. NOTE: Copper is compatible with Firefox versions up to 55, but stops functioning once you upgrade to 56 or above. See [the reason](https://github.com/mkovatsc/Copper/issues/29).

The steps below allow you to downgrade Firefox to version 55 and then install Copper in Ubuntu 16.04.

- Search for deb package of Firefox 55

https://www.google.com/search?q=firefox+55.0+16.04+deb

- Remove existing Firefox, download, install version 55 and freeze it from auto upgrade.

```bash
$ sudo apt-get remove firefox
$ cd /tmp
$ wget https://launchpad.net/~ubuntu-mozilla-security/+archive/ubuntu/ppa/+build/13256035/+files/firefox_55.0.2+build1-0ubuntu0.16.04.1_i386.deb
$ sudo dpkg -i firefox_55.0.2+build1-0ubuntu0.16.04.1_i368.deb
$ sudo apt-mark hold firefox
```

- Start Firefox and install the [Copper add-on](https://addons.mozilla.org/en-US/firefox/addon/copper-270430/). 


## User access to USB
To be able to access the USB without using sudo, the user should be part of the groups `plugdev` and `dialout`.

```bash
$ sudo usermod -a -G plugdev <user>
$ sudo usermod -a -G dialout <user>
```

### Improve stability for CC2538

The modem manager might interfere with the USB for CC2538.
Update the configuration with:
```bash
echo 'ATTRS{idVendor}=="0451", ATTRS{idProduct}=="16c8", ENV{ID_MM_DEVICE_IGNORE}="1"' >> /lib/udev/rules.d/77-mm-usb-device-blacklist.rules
```

### After configuration
Reboot the system after all configurations have been made.

## Clone Contiki-NG

```bash
$ git clone git@github.com:contiki-ng/contiki-ng.git
$ git submodule update --init --recursive
```

*Note*: we recommend cloning and then initializing the submodules rather than using `git clone --recursive`.
The latter results in submodules that use absolute paths to the top-level git, rather than relative paths, which are more flexible for a number of reasons.

[doc:docker]: https://github.com/contiki-ng/contiki-ng/wiki/Docker