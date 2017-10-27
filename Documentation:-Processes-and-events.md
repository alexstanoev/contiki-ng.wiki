## Overview

Applications in Contiki-NG are typically written by using the _Process_ abstraction. Processes are built on top of a lightweight threading library called [Protothreads](http://dl.acm.org/citation.cfm?id=1182811).

## Process Definition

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

## Events and Scheduling

Contiki-NG is built on an event-based execution model, where processes typically perform chunks of work before telling the scheduler that they are waiting for an event, and thereby suspend execution. Such events can be the expiration of a timer, an incoming network packet, or a serial line message being delivered.

Processes are scheduled _cooperatively_, which means that each process is responsible for voluntarily yielding control back to the operating system without executing for too long. Hence, the application developer must make sure that long-running operations are split into multiple process schedulings, allowing such operations to resume at the point where they last stopped.

### Waiting for Events

### Pausing and Yielding

### System-defined Events

Contiki-NG uses a based of system-defined events for common operations, as listed below.

```c
#define PROCESS_EVENT_NONE            0x80
#define PROCESS_EVENT_INIT            0x81
#define PROCESS_EVENT_POLL            0x82
#define PROCESS_EVENT_EXIT            0x83
#define PROCESS_EVENT_SERVICE_REMOVED 0x84
#define PROCESS_EVENT_CONTINUE        0x85
#define PROCESS_EVENT_MSG             0x86
#define PROCESS_EVENT_EXITED          0x87
#define PROCESS_EVENT_TIMER           0x88
#define PROCESS_EVENT_COM             0x89
#define PROCESS_EVENT_MAX             0x8a
```

### User-defined Events

One can also specify new events that are not covered in the system-defined events. The event variable should be defined and declared with an appropriate scope, so that all expected users of the event can access it. The basic case is to have it used only within a single module, and then it can be defined as `static` at the top of the module.

```c
static process_event_t my_app_event;

my_app_event = process_alloc_event();
```