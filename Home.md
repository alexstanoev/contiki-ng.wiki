Contiki-NG is an operating system for resource-constrained devices in the Internet of Things. Contiki-NG contains an RFC-compliant, low-power IPv6 communication stack, enabling Internet connectivity. The system runs on a variety of platforms based on energy-efficient architectures such as the ARM Cortex-M3 and the Texas Instruments MSP430. The code footprint is on the order of a 100 kB, and the memory usage can be configured to be as low as 10 kB.

Most of Contiki-NG is written in the standard C programming language, with the exception of some architecture-specific code that may use compiler extensions and assembly language. The source code is available as open source with a [3-clause BSD license](https://github.com/sics-iot/contiki/wiki/License).

Read [more about Contiki-NG, its history and differences with Contiki classic.](https://github.com/sics-iot/contiki/wiki/More-about-Contiki%E2%80%90NG)

# Documentation

## Setting up Contiki-NG

* [The Contiki-NG build system](https://github.com/sics-iot/contiki/wiki/The-Contiki%E2%80%90NG-build-system)
* [The Contiki-NG configuration system](https://github.com/sics-iot/contiki/wiki/The-Contiki%E2%80%90NG-configuration-system)
* [The Contiki-NG logging system](https://github.com/sics-iot/contiki/wiki/The-Contiki%E2%80%90NG-logging-system)
* [TODO Toolchain installation](https://github.com/sics-iot/contiki/wiki/Toolchain-installation)

## Programming Contiki-NG

* [Introduction to Contiki-NG Programming](https://github.com/sics-iot/contiki/wiki/Introduction-to-Contiki-NG-Programming)
* [TODO Processes and threads](https://github.com/sics-iot/contiki/wiki/Documentation:-Processes-and-threads)
* [Timers and events](https://github.com/sics-iot/contiki/wiki/The-Contiki-NG-timers-and-events)
* [Memory management](https://github.com/sics-iot/contiki/wiki/Documentation:-Memory-management)
* [Multithreading](https://github.com/sics-iot/contiki/wiki/Documentation:-Multithreading)
* We also provide API documentation, albeit partial, via [Doxygen](http://www.contiki-ng.org/ngdoc)

## Key networking modules and services

* [TSCH and 6TiSCH](https://github.com/sics-iot/contiki/wiki/Documentation:-TSCH-and-6TiSCH)
* [6TiSCH 6top sublayer](https://github.com/sics-iot/contiki/wiki/Documentation:-6TiSCH-6top-sub-layer)
* [6TiSCH scheduler Orchestra](https://github.com/sics-iot/contiki/wiki/Documentation:-Orchestra)
* [IPv6 networking stack](https://github.com/sics-iot/contiki/wiki/Documentation:-IPv6)
* [IPv6 multicast](https://github.com/sics-iot/contiki/wiki/Documentation:-IPv6-multicast)
* [The RPL routing protocol](https://github.com/sics-iot/contiki/wiki/Documentation:-RPL)
* [TODO The CoAP application-layer protocol](https://github.com/sics-iot/contiki/wiki/Documentation:-CoAP)
* [IPv6-less networking with NullNet](https://github.com/sics-iot/contiki/wiki/Documentation:-NullNet)

## Storage systems
* [Coffee File System](https://github.com/sics-iot/contiki/wiki/Documentation:-Coffee)
* [TODO Antelope database management system](https://github.com/sics-iot/contiki/wiki/Documentation:-Antelope)

## The Contiki-NG platforms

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

* [Hello, World!](https://github.com/sics-iot/contiki/wiki/Tutorial:-Hello,-World!)
* [TODO timers and events](https://github.com/sics-iot/contiki/wiki/Tutorial:-Timers-and-events)
* [Logging](https://github.com/sics-iot/contiki/wiki/Tutorial:-Logging)
* [NG shell](https://github.com/sics-iot/contiki/wiki/Tutorial:-Shell)
* [IPv6 ping](https://github.com/sics-iot/contiki/wiki/Tutorial:-IPv6-ping)
* [RPL basics](https://github.com/sics-iot/contiki/wiki/Tutorial:-RPL)
* [RPL with border router](https://github.com/sics-iot/contiki/wiki/Tutorial:-RPL-border-router)
* [TSCH and 6TiSCH](https://github.com/sics-iot/contiki/wiki/Tutorial:-TSCH-and-6TiSCH)
* [TODO CoAP](https://github.com/sics-iot/contiki/wiki/Tutorial:-CoAP)
* [RAM and ROM usage](https://github.com/sics-iot/contiki/wiki/Tutorial:-RAM-and-ROM-usage)
* [TODO Running Contiki in Cooja](https://github.com/sics-iot/contiki/wiki/Tutorial:-Running-Contiki-in-Cooja)
* [TODO Running Contiki in Renode](https://github.com/sics-iot/contiki/wiki/Tutorial:-Running-Contiki-in-Renode)

# Organization, etc.

* [TODO Organization](https://github.com/sics-iot/contiki/wiki/Organization)
* [TODO Release cycle](https://github.com/sics-iot/contiki/wiki/Release-cycle)
* [TODO Contributing](https://github.com/sics-iot/contiki/wiki/Contributing)
* [Code style](https://github.com/sics-iot/contiki/wiki/Code-style)
* [TODO Roadmap](https://github.com/sics-iot/contiki/wiki/Roadmap)