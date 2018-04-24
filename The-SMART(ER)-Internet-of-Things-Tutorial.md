# Setup

This tutorial will get you started with Contiki-NG, both systems and networking aspects.
As a development environment, you can download the virtual machine image we provide: **[TODO]**, or run everything natively on Linux ([doc:toolchain-linux]) or OSX ([doc:toolchain-osx]), or use the Docker image ([doc:docker]).

In this tutorial, we will be exploring different development tools:
* Real devices: you program use a Zolertia Firefly device (`make` parameters: `TARGET=zoul BOARD=firefly`).
* Native node: you will run Contiki-NG as a native Unix process, for simple testing of the network stack.
* Cooja simulation: you will use the Cooja network simulator to run networks without the need to program any physical device.

# Getting started

First, run the `hello-world` example, on real devices, native node, and Cooja:
* [Hello, World!](https://github.com/contiki-ng/contiki-ng/wiki/Tutorial:-Hello,-World!)
* [Cooja: getting started](https://github.com/contiki-ng/contiki-ng/wiki/Tutorial:-Running-Contiki%E2%80%90NG-in-Cooja)

**Exercise**:

# Contiki-NG tools

We will now look into a number of tools provided by Contiki-NG:
* [Logging](https://github.com/contiki-ng/contiki-ng/wiki/Tutorial:-Logging)
* [NG shell](https://github.com/contiki-ng/contiki-ng/wiki/Tutorial:-Shell)
* [RAM and ROM usage](https://github.com/contiki-ng/contiki-ng/wiki/Tutorial:-RAM-and-ROM-usage)

**Exercise**:

# Contiki-NG networking

We now turn our attention to the IPv6 stack:
* [IPv6 ping](https://github.com/contiki-ng/contiki-ng/wiki/Tutorial:-IPv6-ping)
* [RPL basics](https://github.com/contiki-ng/contiki-ng/wiki/Tutorial:-RPL)
* [RPL with border router](https://github.com/contiki-ng/contiki-ng/wiki/Tutorial:-RPL-border-router)
* [CoAP](https://github.com/contiki-ng/contiki-ng/wiki/Tutorial:-CoAP)
* [LWM2M](https://github.com/contiki-ng/contiki-ng/wiki/Tutorial:-LWM2M-and-IPSO-Objects)

**Exercise**:

# Homework assignement



[doc:toolchain-linux]: https://github.com/contiki-ng/contiki-ng/wiki/Toolchain-installation-on-Linux
[doc:toolchain-osx]: https://github.com/contiki-ng/contiki-ng/wiki/Toolchain-installation-on-OS-X
[doc:docker]: https://github.com/contiki-ng/contiki-ng/wiki/Docker