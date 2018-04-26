Applications in Contiki-NG are implemented using processes, which are based on a programming abstraction called Protothreads. Protothreads is essentially a lightweight stackless thread-like construct, allowing highly efficient context switching.

Contiki-NG's event-driven kernel schedules a given process whenever an event has been sent to it, either from the kernel of from another process. Such events can be the result of a timer expiring, a sensor value changing, or a network packet having been received. Once scheduled, each process is responsible for yielding control back to the scheduler without executing for too long. This is typically done by waiting for an event.

# A simple Hello-World application.

A Hello-World application, which simply prints the string "Hello, world" to the serial port and then exits, can be written in the C programming language as follows (also see `examples/hello-world/hello-world.c`).

```c
#include "contiki.h"

#include <stdio.h> /* For printf() */
/*---------------------------------------------------------------------------*/
PROCESS(hello_world_process, "Hello world process");
AUTOSTART_PROCESSES(&hello_world_process);
/*---------------------------------------------------------------------------*/
PROCESS_THREAD(hello_world_process, ev, data)
{
  PROCESS_BEGIN();

  printf("Hello, world\n");

  PROCESS_END();
}
```

A process is first declared as follows.

```c
PROCESS(hello_world_process, "Hello world process");
```

In the declaration, the identifier `hello_world_process` will be used to refer to the process in the source code. The string "Hello world process" is used to describe the process, for instance in a process list output. The procress has to be started either automatically at boot time, or manually through a call to the `process_start()` function. In our example, we start it automatically by defining an autostart list of processes, in this case containing just our hello-world process:

```c
AUTOSTART_PROCESSES(&hello_world_process)
```

After declaring our process and putting it in the autostart list, it is time to move to the actual implementation of the process, which at the top level consists of a process thread. The following line marks the start of the process.

```c
PROCESS_THREAD(hello_world_process, ev, data)
```

The `PROCESS_THREAD` macro takes three arguments: 1) The process identifier, 2) An event identifier, and 3) a pointer to an opaque argument for the event.

In our example, the process terminates directly after being scheduled for the first time. In other words, we do not wait for any event except for the `PROCESS_EVENT_INIT` and `PROCESS_EVENT_EXIT`, which we receive when starting (`PROCESS_BEGIN()`) and stopping the process (`PROCESS_END()`). We look at more advanced examples at [doc:tutorials].

[doc:tutorials]: https://github.com/contiki-ng/contiki-ng/wiki#tutorials