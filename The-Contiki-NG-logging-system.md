# Using the logging system

Contiki-NG comes with a logging system that supports per-module log levels. It is implemented as `os/sys/log.c`, `os/sys/log.h` and `os/sys/log-conf.h`. The different log levels, for any given module, are:
* `LOG_LEVEL_NONE`: Logs disabled,
* `LOG_LEVEL_ERR`: Errors,
* `LOG_LEVEL_WARN`: Errors and warnings,
* `LOG_LEVEL_INFO`: Errors, warnings, and information logs,
* `LOG_LEVEL_BDG`: All the above and debug messages,

The file `log-conf.h` shows the different modules that currently support logging: `LOG_CONF_LEVEL_RPL` for RPL`, etc. Log levels can be set from a `project-conf.h` file (see https://github.com/sics-iot/contiki/wiki/The-Contiki-NG-configuraiton-system), with for instance `#define LOG_CONF_LEVEL_RPL LOG_LEVEL_WARN`. See `log-conf.h` for more logging options, such as compact address logging, inclusion of the line of code that issues the log, etc.

# Supporting the logging system in a module

To support per-module logging, a module must define its own flag, e.g. `LOG_CONF_LEVEL_RPL`. The `.c` files that implement the module must then set the following:
```
#include "sys/log.h"
#define LOG_MODULE "RPL"
#define LOG_LEVEL LOG_LEVEL_RPL
```

The first line includes the logging module. The second line defines the string used as a prefix to all logs of this module. The log level is then set to `LOG_LEVEL_RPL`. Is is perfectly possible, while in a debug process, to override the last line with a different log level, for per-file log level.

A basic log is issued as follows:
```
LOG_ERR("some error message\n")
LOG_WARN("some warning\n")
LOG_INFO("some information\n")
LOG_DBG("some debug message\n")
```

At run-time, when the log level is set to e.g. LOG_LEVEL_ERR, this results in:
```
[ ERR: RPL] some error message
```

To append a string to the current line, use the variant of the macros that are suffixed with `_`. For instance:
```
LOG_ERR("some error message.. ")
LOG_ERR_("continued\n")
```

Will issue:
```
[ ERR: RPL] some error message.. continued
```

Finally, the module provides macros suffixed with `_LLADDR` and `_6ADDR` for convenient logging of link-layer addresses and IPv6 addresses, respectively. Example usage:
```
LOG_INFO("adding global IP address ");
LOG_INFO_6ADDR(&ipaddr);
LOG_INFO_("\n");
```

Note the final `LOG_INFO_("\n");`, needed to end the line as none of the `LOG_` macros add a `\n`. This example will issue, e.g.:
```
[INFO: RPL] adding global IP address fd00::aaaa:bbbb:cccc:dddd
```
or, with `LOG_CONF_WITH_COMPACT_ADDR` enabled:
```
[INFO: RPL] adding global IP address 6L-dddd
```
