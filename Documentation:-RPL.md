# Introduction

RPL is an IPv6 routing protocol for lossy and low-power networks specified in [RFC 6550](https://tools.ietf.org/html/rfc6550), which is implemented in Contiki-NG's IPv6 network stack. RPL builds and maintains a Destination-Oriented Directed Acyclic Graph (DODAG) topology that is originates at a designated RPL root node, which is typically also serving as a border router to the Internet. Routing information is disseminated through broadcast beacons aperiodically using [Trickle timers](https://tools.ietf.org/html/rfc6206). The topology is built according to a certain goal by an objective function. Such a goal can be to minimize the Estimated Transmission Count (ETX) on the path from the node to the RPL root, as is in our implementations of the two Objective Functions we support, [MRHOF](https://tools.ietf.org/html/rfc6719) and [0F0](https://tools.ietf.org/html/rfc6552). 

RPL supports different directions of traffic:
* Upward routing: from any node to a toward a root.
* Downward routing: from the root to any node.
* Any-to-any routing: where traffic flows between arbitrary pairs of nodes in the DODAG by routing upwards to their closest common ancestor (or the root in non-storing mode) in the DODAG, and then downward to the destination node.

All upward routing handled by having each node on the path toward the root forwarding traffic through a preferred parent. Downward routing can be handled with two different types of modes: non-storing and storing mode. For non-storing mode, IPv6 source routing is employed, which means that nodes do not have to store routing tables for nodes below them in the DODAG. On the other hand, packets can get large if many hops are along the path, whose addresses would then need to be embedded in the source routing header. For storing node, routing tables are stored on each node, which can impose a significant memory footprint in large networks and be hard to maintain consistently, but there is on the other hand no need for potentially large source routing headers in the IPv6 packets.

# Implementations

Contiki-NG provides two implementations of RPL with different attributes: _RPL Classic_ and _RPL Lite_.

## RPL Classic

RPL Classic is the continuation of the original Contiki's RPL implementation: [ContikiRPL](http://www.diva-portal.org/smash/get/diva2:1042739/FULLTEXT01.pdf). This implementation was created as early as 2009, while the RPL standard was still under development. Over the years, it has gotten a lot of functionality that has been added to the RPL RFC and related RFCs, such as support for multiple instances and DODAGs, storing and non-storing mode, multicasting, and more. Hence, at the price of supporting a lot of functionality from standards and Internet drafts, the implementation has become complex and thus has gotten a large ROM footprint.

## RPL Lite

RPL Lite is Contiki-NG's default RPL implementation. It started as a major rewrite of the 2017 version of ContikiRPL, with a focus on the most important and stable functionality, as the community has experienced in many deployments and research experiments. RPL Lite removes support for storing mode in favor of non-storing mode, and removes the complexity of handling multiple instances and DODAGs. Through these changes, RPL Lite typically exhibits better performance and has a considerably smaller ROM footprint. On the flip side of these optimizations, it has a lower interoperability level with other implementations, which may use storing mode for instance.