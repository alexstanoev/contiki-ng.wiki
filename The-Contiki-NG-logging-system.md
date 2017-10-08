Contiki-NG comes with a logging system that supports per-module log levels. It is implemented as `os/sys/log.c`, `os/sys/log.h` and `os/sys/log-conf.h`. The different log levels, for any given module, are:
* `LOG_LEVEL_NONE`: Logs disabled,
* `LOG_LEVEL_ERR`: Errors,
* `LOG_LEVEL_WARN`: Errors and warnings,
* `LOG_LEVEL_INFO`: Errors, warnings, and information logs,
* `LOG_LEVEL_BDG`: All the above and debug messages,

The file `log-conf.h` shows the different modules that currently support logging: `LOG_CONF_LEVEL_RPL` for RPL`, etc. Log levels can be set from a `project-conf.h` file (see https://github.com/sics-iot/contiki/wiki/The-Contiki-NG-configuraiton-system), with for instance `#define LOG_CONF_LEVEL_RPL LOG_LEVEL_WARN`.

