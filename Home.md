Contiki-NG is an operating system for resource-constrained devices in the Internet of Things. Contiki-NG contains a low-power IPv6 communication stack, uIP. uIP is a small RFC-compliant TCP/IP stack that makes it possible for Contiki-NG to communicate over the Internet. The system runs on a variety of platforms based on energy-efficient architectures such as the ARM Cortex-M3 and the Texas Instruments MSP430. The code footprint is on the order of a 100 kB, and the memory usage can be configured to be as low as 10 kB.

In 2017, Contiki-NG started as a fork of the Contiki operating system with the purpose of making a system focused on standard low-power IPv6 communication in the IoT. Another important goal is to have a regular release cycle and enhanced documentation. Although both systems at the beginning have many common interfaces and modules, we expect them to diverge considerably in the future.

Most of Contiki-NG is written in the standard C programming language, with the exception of some architecture-specific code that may use compiler extensions and assembly language. The source code is available as open source with a 3-clause BSD license.

# Documentation

The Contiki-NG code is documented with Doxygen.
This documentation is available at:
* [Contiki-NG Doxygen page](https://sics-iot.github.io/ngdoc)

The documentation of a number of key modules can be found below:
* [TSCH and 6TiSCH](https://github.com/sics-iot/contiki/wiki/TSCH-and-6TiSCH)
* [6TiSCH 6top sublater](https://github.com/sics-iot/contiki/wiki/6TiSCH-6top-sub-layer)
* [6TiSCH scheduler Orchestra](https://github.com/sics-iot/contiki/wiki/Orchestra)
* [IPv6 networking stack](https://github.com/sics-iot/contiki/wiki/IPv6)
* [IPv6 multicast](https://github.com/sics-iot/contiki/wiki/IPv6-multicast)
* [IP64: NAT64 implementation](https://github.com/sics-iot/contiki/wiki/IP64)

The Contiki-NG platforms are documented below:
* [cc2538dk](https://github.com/sics-iot/contiki/wiki/Platform-cc2538dk)
* [cooja](https://github.com/sics-iot/contiki/wiki/Platform-cooja)
* [jn516x](https://github.com/sics-iot/contiki/wiki/Platform-jn516x)
* [native](https://github.com/sics-iot/contiki/wiki/Platform-native)
* [nrd52dk](https://github.com/sics-iot/contiki/wiki/Platform-nrf52dk)
* [openmote-cc2538](https://github.com/sics-iot/contiki/wiki/Platform-openmote-cc2538)
* [sky](https://github.com/sics-iot/contiki/wiki/Platform-sky)
* [srf06-cc26xx](https://github.com/sics-iot/contiki/wiki/Platform-srf06-cc26xx)
* [zoul](https://github.com/sics-iot/contiki/wiki/Platform-zoul)

# Tutorials

* [The Contiki-NG build system](https://github.com/sics-iot/contiki/wiki/The-Contiki-NG-build-system)

# Getting started with Contiki-NG

Contiki-NG is designed to run on many different platforms. It is also possible to compile and build both the Contiki-NG system and Contiki-NG applications on many different development platforms.

# Application Development

Applications in Contiki-NG are implemented using processes, which are based on a programming abstraction called Protothreads. Protothreads is essentially a lightweight stackless thread-like construct, allowing highly efficient context switching.

A process is scheduled by an event-driven kernel after an event has been sent to the process, either from the kernel of from another process. Such events can be the result of a timer expiring, a sensor value changing, or a network packet having been received. Once scheduled, each process is responsible for yielding control back to the scheduler without executing for too long, which is typically done by waiting for an event. Alternatively, applications can also use the Multi-threading library, which supports a more traditional thread model with one stack per thread.

An example code style file can ba found at https://github.com/sics-iot/contiki/wiki/Code-style
