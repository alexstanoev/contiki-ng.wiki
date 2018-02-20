We recommend using the Contiki-NG Docker image for easy setup of a consistent development environment: [doc:docker].

Alternatively, you can install the toolchains natively on your system.
This page describes how to do so, for OS X.

## Install development tools for Contiki-NG
Start by installing Xcode Command Line Utilities
```bash
xcode-select --install
```

This guide makes extensive usage of [homebrew](https://brew.sh/). If you don't already have it, install it:

```bash
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Using homebrew, install a bunch of helper tools, such as git, srecord, doxygen (to build the API documentation).

```bash
brew install git srecord doxygen uncrustify tuntap ant
```
### Install some python packages
Those are used/needed by some of the Contiki-NG python scripts.

```bash
pip install intelhex pyserial python-magic
```

### Install the ARM GCC toolchain

An ARM compiler is needed to compile for ARM-based platforms such as CC2538DK and Zoul. You should download it from launchpad.net: https://launchpad.net/gcc-arm-embedded. Follow the steps below to download the version used by our continuous integration on Travis.

```bash
wget https://launchpad.net/gcc-arm-embedded/5.0/5-2015-q4-major/+download/gcc-arm-none-eabi-5_2-2015q4-20151219-mac.tar.bz2
tar jxf gcc-arm-none-eabi-5_2-2015q4-20151219-mac.tar.bz2
```

This will create a directory named `gcc-arm-none-eabi-5_2-2015q4` in your current working dir. Add `<working-directory>/gcc-arm-none-eabi-5_2-2015q4/bin` to your path.

You can also try using the latest version, but be prepared to get compilation warnings and/or errors.

### Install the MSP430 toolchain

The best way to achieve this on OS X is through homebrew, using a formula provided in a tap. Follow the instructions here: https://github.com/beshrns/homebrew-mspgcc

### Installing JN compiler
Untested on OS X, but start by reading the JN page for instruction on setting up the JN compiler:
[Set up JN516x](https://github.com/contiki-ng/contiki-ng/wiki/Platform-jn516x)

### Installing NRF sdk
To get the NRF52dk platform to work you will need two things:

* The ARM GCC toolchain (If you have installed it by following the steps above, you don't need to do anything extra).
* The Nordic SDK, see [Platform-nrf52dk](https://github.com/contiki-ng/contiki-ng/wiki/Platform-nrf52dk).

### Install Java JDK for the Cooja network simulator
Nothing exciting here, just download and install Java for OSX. You will need the JDK 8, not just the runtime. 

Then, install `ant`.

```bash
$ brew install ant
```

Note Cooja doesn't work with JDK 9 since it uses a deprecated API, `javax.xml.bind.DatatypeConverter`, by JDK 9.

## Clone Contiki-NG

```bash
$ git clone git@github.com:contiki-ng/contiki-ng.git
$ git submodule update --init --recursive
```

*Note*: we recommend cloning and then initializing the submodules rather than using `git clone --recursive`.
The latter results in submodules that use absolute paths to the top-level git, rather than relative paths, which are more flexible for a number of reasons.

[doc:docker]: https://github.com/contiki-ng/contiki-ng/wiki/Docker