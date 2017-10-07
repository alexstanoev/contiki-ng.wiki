Contiki-NG is an operating system for resource-constrained devices in the Internet of Things. Contiki-NG contains a low-power IPv6 communication stack, uIP. uIP is a small RFC-compliant TCP/IP stack that makes it possible for Contiki-NG to communicate over the Internet. The system runs on a variety of platforms based on energy-efficient architectures such as the ARM Cortex-M3 and the Texas Instruments MSP430. The code footprint is on the order of a 100 kB, and the memory usage can be configured to be as low as 10 kB.

In 2017, Contiki-NG started as a fork of the Contiki operating system with the purpose of making a system focused on standard low-power IPv6 communication on modern IoT platforms. Another important goal is to have a regular release cycle and enhanced documentation. Although both systems at the beginning have many common interfaces and modules, we expect them to diverge considerably in the future.

Most of Contiki-NG is written in the standard C programming language, with the exception of some architecture-specific code that may use compiler extensions and assembly language. The source code is available as open source with a 3-clause BSD license.

# Documentation

The Contiki-NG code is documented here:
* [Contiki-NG Doxygen page](https://sics-iot.github.io/ngdoc/modules.html)
* [The Contiki-NG build system](https://github.com/sics-iot/contiki/wiki/The-Contiki-NG-build-system)
* [TODO The Contiki-NG configuration system](https://github.com/sics-iot/contiki/wiki/The-Contiki-NG-configuraiton-system)

The documentation of a number of key modules can be found below:
* [TSCH and 6TiSCH](https://github.com/sics-iot/contiki/wiki/TSCH-and-6TiSCH)
* [6TiSCH 6top sublater](https://github.com/sics-iot/contiki/wiki/6TiSCH-6top-sub-layer)
* [6TiSCH scheduler Orchestra](https://github.com/sics-iot/contiki/wiki/Orchestra)
* [IPv6 networking stack](https://github.com/sics-iot/contiki/wiki/IPv6)
* [IPv6 multicast](https://github.com/sics-iot/contiki/wiki/IPv6-multicast)
* [IP64: NAT64 implementation](https://github.com/sics-iot/contiki/wiki/IP64)

The Contiki-NG platforms are documented below:
* [cc2538dk: TI cc2538 development kit](https://github.com/sics-iot/contiki/wiki/Platform-cc2538dk)
* [cooja: Cooja native motes platform](https://github.com/sics-iot/contiki/wiki/Platform-cooja)
* [jn516x: NXP jn516x series](https://github.com/sics-iot/contiki/wiki/Platform-jn516x)
* [native: Contiki-NG as a native process](https://github.com/sics-iot/contiki/wiki/Platform-native)
* [nrf52dk: Nordic Semiconductor nRF52 development kit](https://github.com/sics-iot/contiki/wiki/Platform-nrf52dk)
* [openmote-cc2538: OpenMote cc2538](https://github.com/sics-iot/contiki/wiki/Platform-openmote-cc2538)
* [sky: Tmote Sky / TelosB](https://github.com/sics-iot/contiki/wiki/Platform-sky)
* [srf06-cc26xx: TI cc26xx and cc13xx platforms](https://github.com/sics-iot/contiki/wiki/Platform-srf06-cc26xx)
* [zoul: Zolertia Zoul platforms: Firefly, RE-mote and Orion](https://github.com/sics-iot/contiki/wiki/Platform-zoul)

# Tutorials

* [TODO Hello, World!](https://github.com/sics-iot/contiki/wiki/Tutorial-hello-world)
* [TODO Logging](https://github.com/sics-iot/contiki/wiki/Tutorial-logging)
* [TODO Shell](https://github.com/sics-iot/contiki/wiki/Tutorial-shell)
* [TODO Ping](https://github.com/sics-iot/contiki/wiki/Tutorial-ping)
* [TODO RPL](https://github.com/sics-iot/contiki/wiki/Tutorial-rpl)
* [TODO 6TiSCH](https://github.com/sics-iot/contiki/wiki/Tutorial-6tisch)
* [TODO CoAP](https://github.com/sics-iot/contiki/wiki/Tutorial-coap)
* [TODO Application development](https://github.com/sics-iot/contiki/wiki/Application-development)
* [TODO Running Contiki in Cooja](https://github.com/sics-iot/contiki/wiki/Running-Contiki-in-Cooja)
* [TODO Running Contiki in Renode](https://github.com/sics-iot/contiki/wiki/Running-Contiki-in-Renode)

# Developer Resources

* [Code style](https://github.com/sics-iot/contiki/wiki/Code-style)
* [Contributing](https://github.com/sics-iot/contiki/wiki/Contributing)
