Contiki-NG is an operating system for resource-constrained devices in the Internet of Things. Contiki-NG contains an RFC-compliant, low-power IPv6 communication stack, enabling Internet connectivity. The system runs on a variety of platforms based on energy-efficient architectures such as the ARM Cortex-M3 and the Texas Instruments MSP430. The code footprint is on the order of a 100 kB, and the memory usage can be configured to be as low as 10 kB.

In 2017, Contiki-NG started as a fork of the Contiki operating system with the following goals:
* Focus on dependable (reliable and secure), standard-based IPv6 communication;
* Focus on modern IoT platforms, e.g. ARM Cortex M3 and other 32-bit MCUs;
* Modernize the structure, configuration, logging and platforms, to reflect the goals above;
* Improve the documentation, both code API, module description, and tutorials;
* Implement a more agile development process, with easier inclusion of new features, and with periodic releases.

Most of Contiki-NG is written in the standard C programming language, with the exception of some architecture-specific code that may use compiler extensions and assembly language. The source code is available as open source with a [3-clause BSD license](https://github.com/contiki-ng/contiki-ng/wiki/License).

# Main Changes
A non-exhaustive list of new features and changes to Contiki is provided below:
* Network stack: the former RDC and MAC layers are now merged as a single layer, MAC, to better match how standard protocols are defined. The LLSEC layer no longer exists -- link-layer security is implemented by the MAC instead. The NET layer has a more extensive API, with output function and callback. The legacy Rime and IPv4 stacks are gone. NullNet was added, for non-IPv6 networking.
* New structure: all apps are moved as module inside Contiki-NG's main system directory: `os`. All hardware-specific code, i.e. `dev`, `cpu` and `platform` is moved under a top-level directory `arch`. More restructuring was done, mostly with `os/net` and `os/services`. Cooja is now moved as a separate repository, to cleanly segregate development of both projects.
* General cleanup: We removed legacy platforms, modules and protocols. This includes the 8-bit platforms, most 16-bit platforms, the Contiki GUI, non-standard MAC and NET layers, dead code etc. The total number of lines of code in the repository was reduced by about 50%. The cleanup made global changes a lot easier to operate, and enabled many simplifications and optimizations.
* Configuration: we made configuration simpler and consistent across platforms, e.g. fixed the order of inclusion of configuration files.
* RPL-lite: a lightweight implementation of RPL tailored for reliable end-to-end delivery. RPL-lite was validated experimentally in testbeds of all scales and densities, achieving up to 99.999% delivery in downwards routing (see [paper:five-nines-reliability]).
* 6top: the sublayer defined by IETF 6TiSCH to interface IEEE 802.15.4 TSCH with 6LoWPAN. 6top was successfully tested for inter-operability with other implementations including OpenWSN at the ETSI Plugtest in Prague, July 2017.
* Native platform a networking interface: we restored the long-lost ability to run the protocol stack as a native process. Now, it is possible to ping a Contiki-NG native process, to interact with CoAP etc. Most useful for development.
* Logging: a new logging system, with per-module log levels, configurable both at compile-time and run-time.
* Shell: a new shell, tailored for IPv6 node administration, debugging and interop-testing.
* Documentation: we cleaned up the Doxygen documentation, which had lost its clean structure as years passed by. This wiki contains a lot of new content, both documentation and tutorials.

# Getting Around
If you are coming from Contiki, this is what you need to know:
* Documentation and tutorials are available at https://github.com/contiki-ng/contiki-ng/wiki. We still use Doxygen, but most of the content has moved to the wiki. Only code APIs are left as doxygen documentation, available at https://contiki-ng.github.io/ngdoc/modules.html
* The former directory `core` is renamed `os`. `apps` are moved to `os`. The top-level `dev`, `cpu` and `platform` are under a new top-level directory `arch`.
* Examples are still under the top-level `examples` directory
* The configuration system, in particular how the network stack is set up, has changed significantly. Read https://github.com/contiki-ng/contiki-ng/wiki/The-Contiki-NG-configuraiton-system
* The build system is overall unchanged, but offers a number of new handy commands (configuration inspection, intermediate build file generation). It is documented at https://github.com/contiki-ng/contiki-ng/wiki/The-Contiki-NG-build-system

[paper:five-nines-reliability]: https://arxiv.org/pdf/1710.02324.pdf