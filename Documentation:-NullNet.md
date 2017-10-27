Contiki-NG provides NullNet, a network layer that does nothing. NullNet is most useful for testing of lower layer protocols, or for IPv6-less networking in general. NullNet is enabled via the `MAKE_NET` variable, see [doc:configuration].

With NullNet, network-layer packets are created directly by the application, and sent as-is to the MAC layer. On the receiver side, the MAC layer will pass the packet up to NullNet, which will in turn call the application with a callback.

How to use send and receive packets with NullNet is documented at [doc:nullnet-programming].

[doc:nullnet-programming]: https://github.com/contiki-ng/contiki-ng/wiki/Documentation:-NullNet-programming