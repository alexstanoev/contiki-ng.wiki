This tutorial will guide you through using TSCH and 6TiSCH (see [doc:tsch]). We will start from the `hello-world` example with the shell enabled (see [tutorial:shell]) and with MAC logs set to the maximum level (`LOG_CONF_LEVEL_MAC` set to `LOG_LEVEL_DBG`, see [tutorial:logging]).

To enable TSCH, all you need to do is to set it as the MAC layer in the project Makefile:
```
MAKE_MAC = MAKE_MAC_TSCH
```

This will configure the system for TSCH, and if IPv6 and RPL is enabled (which is the default case), will also setup 6TiSCH, i.e. configure the network for smooth interaction between TSCH and IPv6. By default, it runs the 6TiSCH minimal schedule with slotframe length of `TSCH_SCHEDULE_DEFAULT_LENGTH` (use `viewconf` to find out your configuration).

Compile and program two nodes, and pick one that you will use as coordinator. From the shell, set the node as coordinator:
```
> tsch-set-coordinator 1
Setting as TSCH coordinator
```

The node will create a TSCH network and start advertising it through Enhanced Beacons (EBs). The other node should be scanning on all active channels. Once it receives an EB, it should join the network. Note that this can take a while, depending on the EB period (see `TSCH_EB_PERIOD` and `TSCH_MAX_EB_PERIOD`) and the channel hopping sequence (see `TSCH_DEFAULT_HOPPING_SEQUENCE` and `` TSCH_JOIN_HOPPING_SEQUENCE`). In the default settings, it can take up to a few minutes.

On the other node, type `tsch-status` to check if the node has joined the network yet:
```
> tsch-status
TSCH status:
-- Is coordinator: 0
-- Is associated: 1
-- PAN ID: 0xabcd
-- Is PAN secured: 0
-- Join priority: 1
-- Time source: 0012.4b00.0616.0fcc
-- Last synchronized: 3 seconds ago
-- Drift w.r.t. coordinator: 4 ppm
```

Nodes should now be able to ping one another, as in [tutorial:ipv6-ping].  You can enable TSCH logs from the shell to find out more about how TSCH operates. When setting the log level to the maximum (`LOG_LEVEL_DBG`, or `4`), TSCH will output detailed per-log slots. These come from the `tsch-log.[ch]` module, which saves key information in every slot and dumps it over serial as soon as it can do so without interfering with TSCH timings. Try:
```
log mac 4
```

You will get many logs. In fact, one (or two) line(s) for each slot in which a transmission (tx) or reception (rx) takes place. We detail the main types of logs here:
```
[INFO: TSCH-LOG  ] {asn-0.24c07 link-0-7-0-0 ch-20} bc-0-0 rx LL-0fcc->LL-NULL, len 35, seq 237, dr -1, edr 1
```

All TSCH logs are prefixed by information within `{}`. First comes the ASN (Absolute Slot Number). Then some information about the TSCH link: slotframe handle, slotframe length, time offset, channel offset. Last comes the physical channel (here, 20).

What follows is specific to slots where a reception (rx) happen: `bc/uc` stands for broadcast/unicast. The next bit indicates if this was a data packet or an EB. The next bit indicates if the packet was secured or not. Then comes 'rx' to indicate a reception. Then come, in a compact form, the source and destination addresses for this packet. Then follow the length of the packet and its MAC sequence number. Finally, `dr` indicates the drift correction that was applied when receiving, in rtimer ticks, and `edr` is the opposite of `dr`.

Let's look at a transmission:
```
[INFO: TSCH-LOG  ] {asn-0.306f3 link-0-7-0-0 ch-20} bc-0-0 tx LL-0fc4->LL-NULL, len 35, seq 188, st 0 1
```

The first part between `{}` is identical. Then comes the same information as above, `bc-0-0`. Then `tx` indicates a transmission. It is followed by the compact source and destination addresses. Then the length and sequence number. Finally, `st 0 1` indicates the status of the transmission. The first integer is a MAC status, as defined in `mac.h`. `0` indicates success. `2` indicates no-ack. The last integer indicates the transmission count for this particular packet. Here, this was the first (and only) attempt.

Now for a unicast transmission:
```
[INFO: TSCH-LOG  ] {asn-0.3591e link-0-7-0-0 ch-26} uc-1-0 tx LL-0fc4->LL-0fcc, len 32, seq 102, st 0 1, dr 1
```

This is almost identical to the case above, except for the ending `dr 1`. This shows the drift correction applied by the node, after receiving an ACK from its time source.

When communication goes wrong, you get something like:
```
[INFO: TSCH-LOG  ] {asn-0.38230 link-0-7-0-0 ch-15} uc-1-0 tx LL-0fc4->LL-0084, len 32, seq 103, st 2 1
[INFO: TSCH-LOG  ] {asn-0.38237 link-0-7-0-0 ch-20} uc-1-0 tx LL-0fc4->LL-0084, len 32, seq 103, st 2 2
[INFO: TSCH-LOG  ] {asn-0.38268 link-0-7-0-0 ch-15} uc-1-0 tx LL-0fc4->LL-0084, len 32, seq 103, st 2 3
[INFO: TSCH-LOG  ] {asn-0.38299 link-0-7-0-0 ch-25} uc-1-0 tx LL-0fc4->LL-0084, len 32, seq 103, st 2 4
[INFO: TSCH-LOG  ] {asn-0.38356 link-0-7-0-0 ch-26} uc-1-0 tx LL-0fc4->LL-0084, len 32, seq 103, st 2 5
[INFO: TSCH-LOG  ] {asn-0.383e9 link-0-7-0-0 ch-25} uc-1-0 tx LL-0fc4->LL-0084, len 32, seq 103, st 2 6
[INFO: TSCH-LOG  ] {asn-0.384b4 link-0-7-0-0 ch-15} uc-1-0 tx LL-0fc4->LL-0084, len 32, seq 103, st 2 7
[INFO: TSCH-LOG  ] {asn-0.3856a link-0-7-0-0 ch-26} uc-1-0 tx LL-0fc4->LL-0084, len 32, seq 103, st 2 8
```

Which shows eight consecutive failed attempts (`st 2`, and transmission count increasing from 1 to 8).




[doc:tsch]: https://github.com/sics-iot/contiki/wiki/Documentation:-TSCH-and-6TiSCH
[tutorial:shell]: https://github.com/sics-iot/contiki/wiki/Tutorial:-Shell
[tutorial:logging]: https://github.com/sics-iot/contiki/wiki/Tutorial:-Logging
[tutorial:ipv6-ping]: https://github.com/sics-iot/contiki/wiki/Tutorial:-IPv6-ping