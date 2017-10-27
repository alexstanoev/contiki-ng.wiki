We continue here from the IPv6 ping example ([tutorial:ipv6-ping]). We will look at how the RPL protocol ([doc:rpl]). To start with, we will build a stand-alone network, that is, with no connectivity to outside networks. In a stand-alone network, you do not need a border router -- only node acting as root. The next tutorial ([tutorial:rpl-border-router]) will show you how add Internet connectivity with via a border router.

In Contiki-NG, RPL is enabled by default, with the RPL-lite implementation. Compile the example, and flash two or more nodes. Select one node that will act as DAG root, i.e., initiate the construction of a RPL network. Log in to this node.

Using the shell, set the node as DAG root with `rpl-set-root`:
```
> rpl-set-root 1
Setting as DAG root with prefix fd00::/64
```

This stars a root with the default prefix (`fd00::/64`). A different prefix can be provided as parameter. The root will start advertising the DAG via DIOs. Other nodes willing to join send periodic DIS, which will force neighbors to reset their Trickle timer (and send more DIOs).

Try `rpl-status` to inspect a node's internal RPL state. At the root:
```
> rpl-status
RPL status:
-- Instance: 0
-- DAG root
-- DAG: fd00::212:4b00:616:fcc, version 240
-- Prefix: fd00::/64
-- MOP: Non-storing
-- OF: MRHOF
-- Hop rank increment: 128
-- Default lifetime: 1800 seconds
-- State: Reachable
-- Preferred parent: (NULL IP addr)
-- Rank: 128
-- Lowest rank: 65535 (1024)
-- DTSN out: 240
-- DAO sequence: last sent 240, last acked 240
-- Trickle timer: current 13, min 12, max 20, redundancy 0
```

Or at another node:
```
> rpl-status
RPL status:
-- Instance: 0
-- DAG node
-- DAG: fd00::212:4b00:616:fcc, version 240
-- Prefix: fd00::/64
-- MOP: Non-storing
-- OF: MRHOF
-- Hop rank increment: 128
-- Default lifetime: 1800 seconds
-- State: Reachable
-- Preferred parent: fe80::212:4b00:616:fcc
-- Rank: 489
-- Lowest rank: 489 (1024)
-- DTSN out: 240
-- DAO sequence: last sent 241, last acked 241
-- Trickle timer: current 12, min 12, max 20, redundancy 0
```

Back to the root node, inspect the installed routing entries with `routes`:
```
> routes
Default route:
-- None
Routing links (2 in total):
-- fd00::212:4b00:616:fcc (DODAG root) (lifetime: infinite)
-- fd00::212:4b00:616:fc4 to fd00::212:4b00:616:fcc (lifetime: 1620 seconds)
```

This shows all the routing links (RPL non-storing mode) known at the root, enabling downward routing. You should now be able to ping any node in the network (even if over multiple hops), using its global IPv6 address:
```
> ping fd00::212:4b00:616:fcc
Pinging fd00::212:4b00:616:fcc
Received ping reply from fd00::212:4b00:616:fcc, len 4, ttl 64, delay 7 ms
```

You can manually reset the Trickle timer and neighbor entries with a RPL local repair, using the shell command `rpl-local-repair`.
Or you can even re-initiate the DAG construction from scratch with a RPL global repair, using `rpl-global-repair`.

[doc:rpl]: https://github.com/contiki-ng/contiki-ng/wiki/Documentation:-RPL
[tutorial:rpl-border-router]: https://github.com/contiki-ng/contiki-ng/wiki/Tutorial:-RPL-border-router
[tutorial:ipv6-ping]: https://github.com/contiki-ng/contiki-ng/wiki/Tutorial:-IPv6-ping