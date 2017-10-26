A number of example applications for Contiki-NG are provided under `examples` in the root directory. In this tutorial, we will show how the `hello-world` example works. This classic programming example will just print "Hello, World!" to the serial port. It illustrates how processes are defined, and how to make sure that the operating system automatically starts a process after booting up. To find out how this example is implemented, see [doc:programming].

# Running the example as a native node

Type the following commands in a shell to run the example in native mode, i.e., directly in on your workstation.

```shell
$ cd examples/hello-world
$ make TARGET=native
$ ./hello-world.native
```

You first see the Contiki-NG boot messages and then a line with the string "Hello, world". After executing the application, the system will continue to run, but you will not receive any user application output. Once the only remaining user application process has exited, it will mainly be the network stack that continues to generate system activity, and it will not print anything unless debugging has been enabled. Note that the warning regarding opening the tun device can be ignored, as this example does not depend on the networking functionality.

    Contiki-3.x-3638-gc1a917a started with IPV6, RPL
    Contiki started with address 1.2.3.4.5.6.7.8
    Warning: failed to open tun device (you may be lacking permission). Running without network.
    MAC nullmac NETWORK tun6
    Tentative link-local IPv6 address fe80:0000:0000:0000:0302:0304:0506:0708
    IPv6 addresses: fd00::302:304:506:708
    fe80::302:304:506:708
    Hello, world

# Running the example on a real device

To run the same project on an IoT device such as the Zolertia RE-Mote (make sure the necessary toolchains are installed, see [doc:toolchain-installation]), you can instead run the following shell commands.

```shell
$ make TARGET=zoul hello-world.upload login
```

This will first program the IoT device with the compiled system firmware, and the connect to the first available serial port. Note that you may have to make arrangements in your OS to give permission to your user to access a particular serial port (on Linux, try `sudo adduser <username> dialout`, and the log off your session and in again).

To connect to a specific serial port (e.g., `/dev/ttyUSB3`), change the above command to

```shell
$ make TARGET=zoul MOTES=/dev/ttyUSB3 hello-world.upload login
```

# Tips

Note that you can use `maketarget` so save a given target and board, so you do no longer have to specify it every single time you call make (see doc:build-system):
```
$ make TARGET=zoul savetarget
```

Next times you type use make, you should see the message:
```
using saved target 'zoul'
```

You can also check your configuration, target, board etc. with `viewconf`:
```
$ make viewconf
using saved target 'zoul'
----------------- Make variables: --------------
##### "TARGET": ________________________________ zoul
##### "BOARD": _________________________________ remote-revb
##### "MAKE_MAC": ______________________________ MAKE_MAC_TSCH
##### "MAKE_NET": ______________________________ MAKE_NET_IPV6
##### "MAKE_ROUTING": __________________________ MAKE_ROUTING_RPL_LITE
----------------- C variables: -----------------
##### "PROJECT_CONF_PATH": _____________________ == PROJECT_CONF_PATH
##### "CONTIKI_VERSION_STRING": ________________ == "Contiki-3.x-3692-g55b446d"
##### "IEEE802154_CONF_PANID":__________________ == 0xabcd
##### "FRAME802154_CONF_VERSION":_______________ == (0x02)
##### "TSCH_CONF_DEFAULT_HOPPING_SEQUENCE": ____ -> (uint8_t[]){ 15, 25, 26, 20 }
##### "TSCH_CONF_JOIN_HOPPING_SEQUENCE": _______ -> (uint8_t[]){ 15, 25, 26, 20 }
##### "TSCH_CONF_EB_PERIOD": ___________________ -> (16 * 128)
##### "TSCH_CONF_MAX_EB_PERIOD": _______________ -> (16 * 128)
##### "TSCH_CONF_DEFAULT_TIMESLOT_LENGTH": _____ == 10000
##### "TSCH_CONF_SCHEDULE_DEFAULT_LENGTH": _____ -> TSCH_CHEDULE_DEFAULT_LENGTH
##### "QUEUEBUF_CONF_NUM": _____________________ == 8
##### "NBR_TABLE_CONF_MAX_NEIGHBORS": __________ == 16
##### "NETSTACK_MAX_ROUTE_ENTRIES": ____________ == 16
##### "UIP_CONF_BUFFER_SIZE": __________________ == 1280
##### "UIP_CONF_UDP": __________________________ == 1
##### "UIP_CONF_UDP_CONNS": ____________________ == 8
##### "UIP_CONF_TCP": __________________________ == 0
##### "UIP_CONF_TCP_CONNS": ____________________ == 0
##### "UIP_CONF_ND6_SEND_RA": __________________ == 0
##### "UIP_CONF_ND6_SEND_NS": __________________ == 0
##### "UIP_CONF_ND6_SEND_NA": __________________ == 1
##### "UIP_CONF_ND6_AUTOFILL_NBR_CACHE": _______ == 1
##### "SICSLOWPAN_CONF_FRAG": __________________ == 1
##### "SICSLOWPAN_CONF_COMPRESSION": ___________ == SICSLOWPAN_COMPRESSION_IPHC
##### "LOG_CONF_LEVEL_RPL": ____________________ == LOG_LEVEL_NONE
##### "LOG_CONF_LEVEL_TCPIP": __________________ == LOG_LEVEL_NONE
##### "LOG_CONF_LEVEL_IPV6": ___________________ == LOG_LEVEL_NONE
##### "LOG_CONF_LEVEL_6LOWPAN": ________________ == LOG_LEVEL_NONE
##### "LOG_CONF_LEVEL_NULLNET": ________________ == LOG_LEVEL_NONE
##### "LOG_CONF_LEVEL_MAC": ____________________ == LOG_LEVEL_NONE
##### "LOG_CONF_LEVEL_FRAMER": _________________ == LOG_LEVEL_NONE
##### "LOG_CONF_LEVEL_6TOP": ___________________ == LOG_LEVEL_NONE
------------------------------------------------
'==' Means the flag is set to a given a value
'->' Means the flag is unset; instead, the default value is shown
To view more Make variables, edit ../../Makefile.include, rule 'viewconf'
To view more C variables, edit ../../tools/viewconf.c
```

[doc:toolchain-installation]: https://github.com/sics-iot/contiki/wiki/Toolchain-installation
[doc:build-system]: https://github.com/sics-iot/contiki/wiki/The-Contiki%E2%80%90NG-build-system
[doc:programming]: https://github.com/sics-iot/contiki/wiki/Introduction-to-Contiki-NG-Programming