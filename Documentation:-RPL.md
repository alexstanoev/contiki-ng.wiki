Contiki-NG provides two implementations of RPL, an IPv6 routing protocol for lossy and low-power networks specified in [RFC 6550](https://tools.ietf.org/html/rfc6550). RPL builds and maintains a destination-oriented directed Acyclic Graph (DODAG) topology that is originates at a designated RPL root node, which is typically also serving as a border router to the Internet. Routing information is disseminated aperiodically using [Trickle timers](https://tools.ietf.org/html/rfc6206). The topology is built according to a certain goal by an objective function, such as the Estimated Transmission Count (ETX). RPL supports different directions of traffic:

* Upward routing: from any node to a toward a root.
* Downward routing: from the root to any node.
* Any-to-any routing: where traffic flows between arbitrary pairs of nodes in the DODAG by routing upwards to their closest common ancestor in the DODAG, and then downward to the destination node.

# RPL Classic

RPL Classic is the continuation of the original Contiki's RPL implementation: [ContikiRPL](http://www.diva-portal.org/smash/get/diva2:1042739/FULLTEXT01.pdf). This implementation was created as early as 2009, while the RPL standard was still under development. Over the years, it has gotten a lot of functionality that has been added to the RPL RFC and related RFCs, such as support for multiple instances and DODAGs, storing and non-storing mode, multicasting, and more. Hence, at the price of supporting a lot of functionality from standards and Internet drafts, the implementation has become complex and thus has gotten a large ROM footprint.

# RPL Lite

RPL Lite started as a major rewrite of the 2017 version of ContikiRPL, with a focus on the most important and stable functionality, as the community has experienced in many deployments and research experiments. RPL Lite removes support for storing mode in favor of non-storing mode, and removes the complexity of handling multiple instances and DODAGs. Through these changes, RPL Lite typically exhibits better performance and has a considerably smaller ROM footprint. On the flip side of these optimizations, it has a lower interoperability level with other implementations, which may use storing mode for instance.