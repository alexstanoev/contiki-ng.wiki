Contiki-NG has plenty of configuration knobs, to tailor the system to the needs of any given project and platform. Most of the configuration is done via `.h` files. Some configuration (netstack configuration, module inclusion) is done via the project `Makefile`.

# Modules
Projects can include their own modules, that is, sub-directories of the top-level `os`, via the Makefile variable `MODULES`. For instance, `MODULES = os/net/app-layer/coap` includes the CoAP protocol. To understand the order of inclusion of Makefiles, see https://github.com/sics-iot/contiki/wiki/The-Contiki-NG-build-system.

The networking stack has two main layers: the MAC (Medium Access Control) layer and the NET (Network) layer. These are also configured from the project Makefile, as described next.

# Networking Stack: MAC Layer
To select a MAC layer, set the Make variable `MAKE_MAC` with one of the following values:
* `MAKE_MAC_NULLMAC`: A MAC layer that does nothing. No packet transmission nor reception.
* `MAKE_MAC_CSMA` (default): The IEEE 802.15.4 non-beacon-enabled mode, which uses CSMA on always-on radios.
* `MAKE_MAC_TSCH` (default): The IEEE 802.15.4 TSCH (TimeSlotted Channel Hopping) mode. This is a globally-synchronized, scheduled, frequency-hopping MAC, documented at https://github.com/sics-iot/contiki/wiki/Documentation:-TSCH-and-6TiSCH
* `MAKE_MAC_OTHER`: None of the above. Useful to specify a different, custom MAC.

Regardless of the flag above, the `.h` file can specify their own implementation of the MAC via the flag `NETSTACK_CONF_MAC`. This enables alternative implementations of NullMAC, CSMA or TSCH. When `MAKE_MAC_OTHER` is set, `NETSTACK_CONF_MAC` is mandatory.

# Networking Stack: NET Layer
To select a NET layer, set the Make variable `MAKE_NET` with one of the following values:
* `MAKE_NET_NULLNET`: A NET layer that does nothing. Packets are relayed up/down the stack, unmodified. See https://github.com/sics-iot/contiki/wiki/Documentation:-NullNet
* `MAKE_NET_IPV6` (default): The uIP low-power IPv6 stack, with 6LoWPAN and RPL. by default, RPL is enabled (`CONTIKI_WITH_RPL`) and more specifically the RPL-lite version (`CONTIKI_WITH_RPL_LITE`). See https://github.com/sics-iot/contiki/wiki/Documentation:-IPv6
* `MAKE_NET_OTHER`: None of the above. Useful to specify a different, custom MAC.

Regardless of the flag above, the `.h` file can specify their own implementation of the NET via the flag `NETSTACK_CONF_NET`. This enables alternative implementations of NullNet or IPv6. When `MAKE_NET_OTHER` is set, `NETSTACK_CONF_NET` is mandatory.

# System configuration

