Contiki-NG provides a shell that enables interactive IPv6 host inspection and maintenance. 

To enable the shell in your project, first add it to the module list in your Makefile:
```
MODULES += os/services/shell
```

Then, in your process, make sure the shell is initialized:
```
#include "serial-shell.h"
...
serial_shell_init();
```

Now compile the firmware, flash a node, and connect to its serial interface (see [tutorial:hello-world]). Press enter to get a prompt:
```
Command not found. Type 'help' for a list of commands
0012.4b00.0616.0fcc>
```

`help` will show you the list of available commands:
```
0012.4b00.0616.0fcc> help
Available commands:
'> help': Shows this help
'> reboot': Reboot the board by watchdog_reboot()
'> ip-addr': Shows all IPv6 addresses
'> ip-nbr': Shows all IPv6 neighbors
'> log module level': Sets log level (0--4) for a given module (or "all"). For module "mac", level 4 also enables per-slot logg'> ping addr': Pings the IPv6 address 'addr'
'> rpl-set-root 0/1 [prefix]': Sets node as root (on) or not (off). A /64 prefix can be optionally specified.
'> rpl-status': Shows a summary of the current RPL state
'> rpl-global-repair': Triggers a RPL global repair
'> rpl-local-repair': Triggers a RPL local repair
'> routes': Shows the route entries
```

Try `ip-aadr`:
```
0012.4b00.0616.0fcc> ip-addr
Node IPv6 addresses:
-- fe80::212:4b00:616:fcc
```

Awesome, our node already has an IPv6 address! This is a link-local (prefix `fe80`). We will get started with IPv6 communication in [tutorial:ipv6-ping].

[tutorial:hello-world]: https://github.com/sics-iot/contiki/wiki/Tutorial:-Hello,-World!
[tutorial:ipv6-ping]: https://github.com/sics-iot/contiki/wiki/Tutorial:-IPv6-ping