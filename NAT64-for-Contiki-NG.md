# NAT64
NAT64 is used to allow IPv6 only devices to communicate with IPv4 devices. NAT64 combines a NAT mechanism with address translation so that a specially formatted IPv6 address is converted into a regular IPv4 address. Using this any 6LoWPAN device can connect to a IPv4 host on the Internet.

# Running NAT64 / Jool
If you want to setup NAT64 on a linux machine there is a complete implementation called Jool. If you set this
up on the same machine that is running the border-router for Contiki-NG you can get all your Contiki-NG devices to access IPv4 Internet.

## Installing Jool
Jool consists of two parts - Kernel modules, and User-space tools - both need to be installed to make use of the NAT64 Jool.

Follow the guide at https://www.jool.mx/en/install-mod.html for the kernel modules, followed by the 
https://www.jool.mx/en/install-usr.html for the user tools.
