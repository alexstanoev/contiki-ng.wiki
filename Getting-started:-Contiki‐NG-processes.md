Applications in Contiki-NG are typically written by using the _Process_ abstraction. Processes are built on top of a lightweight threading library called [Protothreads](http://dl.acm.org/citation.cfm?id=1182811).

# Process Definition

A process is first declared at the top of a source file. The `PROCESS()` macro takes two arguments: one is the variable with which we identify the process, and the other is the name of the process. On the second line, we tell Contiki-NG that this process should be automatically started directly after the system has booted up. Multiple processes can be specified here by separating them with commas. If the `AUTOSTART_PROCESSES()` line does not include an existing process, then that process has to be started manually by using the `process_start()` function.

```c
#include "contiki.h" /* Main include file for OS-specific modules. */
#include <stdio.h> /* For printf. */

PROCESS(test_proc, "Test process");
AUTOSTART_PROCESSES(&test_proc);
```

A basic process can then be implemented as follows.

```c
PROCESS_THREAD(test_proc, ev, data)
{
  PROCESS_BEGIN();

  printf("Hello, world!\n");

  PROCESS_END();
}
```

The `PROCESS_THREAD()` macro first takes the identifier of the processes specified in the `PROCESS()` call. The `ev` and `data` arguments contain the value of an incoming event, and an optional pointer to an event argument object. The `PROCESS_BEGIN()` marks the place where the process execution will start. In most cases, programmers should avoid placing code above this statement in the `PROCESS_THREAD()` body, except for variable definitions.

For our basic process implementation, we do not have to be concerned with any event handling, as we are only executing a single statement before implicitly exiting the process by letting it reach the `PROCESS_END()` call.

# More about scheduling

For about scheduling and events, see [doc:events].

[doc:events]: https://github.com/contiki-ng/contiki-ng/wiki/Documentation%3A-Processes-and-events