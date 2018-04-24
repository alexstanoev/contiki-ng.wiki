# Setup

This tutorial will get you started with Contiki-NG, both systems and networking aspects.
As a development environment, you can download the virtual machine image we provide: **[TODO]**, or run everything natively on Linux ([doc:toolchain-linux]) or OSX ([doc:toolchain-osx]), or use the Docker image ([doc:docker]).

In this tutorial, we will be exploring different development tools:
* Real devices: you program use a Zolertia Firefly device (`make` parameters: `TARGET=zoul BOARD=firefly`).
* Native node: you will run Contiki-NG as a native Unix process, for simple testing of the network stack.
* Cooja simulation: you will use the Cooja network simulator to run networks without the need to program any physical device.

# Getting started

[doc:toolchain-linux]: https://github.com/contiki-ng/contiki-ng/wiki/Toolchain-installation-on-Linux
[doc:toolchain-osx]: https://github.com/contiki-ng/contiki-ng/wiki/Toolchain-installation-on-OS-X
[doc:docker]: https://github.com/contiki-ng/contiki-ng/wiki/Docker