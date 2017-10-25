Contiki-NG has plenty of configuration knobs, to tailor the system to the needs of any given project and platform. Most of the configuration is done via `.h` files. Some configuration (netstack configuration, module inclusion) is done via the project `Makefile`.

# Modules
Projects can include their own modules, that is, sub-directories of the top-level `os`, via the Makefile variable `MODULES`. For instance, `MODULES = os/net/app-layer/coap` includes the CoAP protocol. To understand the order of inclusion of Makefiles, see [doc:build-system].

The networking stack has two main layers: the MAC (Medium Access Control) layer and the NET (Network) layer. These are also configured from the project Makefile, as described next.

# Network Stack: MAC Layer
To select a MAC layer, set the Make variable `MAKE_MAC` with one of the following values:
* `MAKE_MAC_NULLMAC`: A MAC layer that does nothing. No packet transmission nor reception.
* `MAKE_MAC_CSMA` (default): The IEEE 802.15.4 non-beacon-enabled mode, which uses CSMA on always-on radios.
* `MAKE_MAC_TSCH` (default): The IEEE 802.15.4 TSCH (TimeSlotted Channel Hopping) mode. This is a globally-synchronized, scheduled, frequency-hopping MAC (see [doc:6tisch])
* `MAKE_MAC_OTHER`: None of the above. Useful to specify a different, custom MAC.

Regardless of the flag above, the `.h` file can specify their own implementation of the MAC via the flag `NETSTACK_CONF_MAC`. This enables alternative implementations of NullMAC, CSMA or TSCH. When `MAKE_MAC_OTHER` is set, `NETSTACK_CONF_MAC` is mandatory.

# Network Stack: NET Layer
To select a NET layer, set the Make variable `MAKE_NET` with one of the following values:
* `MAKE_NET_NULLNET`: A NET layer that does nothing. Packets are relayed up/down the stack, unmodified. See [doc:nullnet]
* `MAKE_NET_IPV6` (default): The uIP low-power IPv6 stack, with 6LoWPAN and RPL. by default, RPL is enabled (`CONTIKI_WITH_RPL`) and more specifically the RPL-lite version (`CONTIKI_WITH_RPL_LITE`). See [doc:ipv6]
* `MAKE_NET_OTHER`: None of the above. Useful to specify a different, custom MAC.

Regardless of the flag above, the `.h` file can specify their own implementation of the NET via the flag `NETSTACK_CONF_NET`. This enables alternative implementations of NullNet or IPv6. When `MAKE_NET_OTHER` is set, `NETSTACK_CONF_NET` is mandatory.

# System configuration
All other configuration parameters are set from the `.h` files. To set project-specific configurations, create a `project-conf.h` file inside the project directory. For instance, to enable TCP, set `#define UIP_CONF_TCP 1`. A list of commonly used configuration flags is shown in `os/contiki-default-conf.h`.

There are a number of different `.h` files included in the following order:
* `project-conf.h`: Project-specific configuration. Comes first, i.e., can set flags to any value.
* `contiki-conf.h`. This is a platform-specific configuration file. Often also includes CPU-specific `.h` files. Comes second, i.e., will set a number of platform-specific flags that match what the project needs.
* `contiki-default-conf.h`. This comes third, and defines defaults for a number of Contiki-NG parameters. This is also useful as a reference of common configuration flags.
* Module-specific `.h` files: These, such as for instance `uip.h`, come last, i.e., they set default values for parameters not defined in any of the above files.

It is sometimes easy to lose track of which flags are set or not. To inspect your current configuration, try e.g. `make TARGET=zoul viewconf`:
```
----------------- Make variables: --------------
##### "TARGET": ________________________________ zoul
##### "BOARD": _________________________________ remote-revb
##### "MAKE_MAC": ______________________________ MAKE_MAC_CSMA
##### "MAKE_NET": ______________________________ MAKE_NET_IPV6
##### "CONTIKI_WITH_RPL": ______________________ 1
##### "CONTIKI_WITH_RPL_LITE": _________________ 1
----------------- C variables: -----------------
##### "PROJECT_CONF_PATH": _____________________ PROJECT_CONF_PATH
##### "MAC_CONF_WITH_NULLMAC": _________________ MAC_CONF_WITH_NULLMAC
##### "MAC_CONF_WITH_CSMA": ____________________ 1
##### "MAC_CONF_WITH_TSCH": ____________________ MAC_CONF_WITH_TSCH
##### "MAC_CONF_WITH_OTHER": ___________________ MAC_CONF_WITH_OTHER
##### "NETSTACK_CONF_WITH_NULLNET": ____________ NETSTACK_CONF_WITH_NULLNET
##### "NETSTACK_CONF_WITH_IPV6": _______________ 1
##### "NETSTACK_CONF_WITH_OTHER": ______________ NETSTACK_CONF_WITH_OTHER
##### "CONTIKI_VERSION_STRING": ________________ "Contiki-3.x-3638-gc1a917a"
##### "AUTOSTART_ENABLE": ______________________ AUTOSTART_ENABLE
##### "QUEUEBUF_CONF_NUM": _____________________ 8
##### "NBR_TABLE_CONF_MAX_NEIGHBORS": __________ 16
##### "NETSTACK_MAX_ROUTE_ENTRIES": ____________ 16
##### "UIP_CONF_BUFFER_SIZE": __________________ 1280
##### "UIP_CONF_ROUTER": _______________________ 1
##### "NBR_TABLE_FIND_REMOVABLE": ______________ rpl_nbr_policy_find_removable
##### "UIP_CONF_UDP": __________________________ 1
##### "UIP_CONF_UDP_CONNS": ____________________ 8
##### "UIP_CONF_TCP": __________________________ 0
##### "UIP_CONF_TCP_CONNS": ____________________ 8
##### "UIP_CONF_ND6_SEND_RA": __________________ (1 && !1)
##### "UIP_CONF_ND6_SEND_NS": __________________ (1 && !1)
##### "UIP_CONF_ND6_AUTOFILL_NBR_CACHE": _______ (!(1 && !1))
##### "UIP_CONF_ND6_SEND_NA": __________________ (1)
##### "SICSLOWPAN_CONF_FRAG": __________________ 1
##### "SICSLOWPAN_CONF_MAC_MAX_PAYLOAD": _______ (127 - 2)
##### "SICSLOWPAN_CONF_COMPRESSION": ___________ SICSLOWPAN_COMPRESSION_IPHC
------------------------------------------------
To view more Make variables, edit ../../Makefile.include, rule 'viewconf'
To view more C variables, edit ../../tools/viewconf.c
```

[doc:build-system]: https://github.com/sics-iot/contiki/wiki/The-Contiki-NG-build-system
[doc:6tisch]: https://github.com/sics-iot/contiki/wiki/Documentation:-TSCH-and-6TiSCH
[doc:ipv6]: https://github.com/sics-iot/contiki/wiki/Documentation:-IPv6
[doc:nullnet]: https://github.com/sics-iot/contiki/wiki/Documentation:-NullNet