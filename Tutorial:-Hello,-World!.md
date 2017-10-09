In this tutorial, we will go show how to create a Contiki-NG application that simply prints "Hello, World!" to the serial port. This tutorial illustrates how processes are defined, and how to make sure that the operating system automatically starts them after booting up.

The whole Hello-World application can be written in the C programming language as follows.

<syntaxhighlight lang="C" line='line'>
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
</syntaxhighlight>

Applications in Contiki-NG are implemented using processes, which are based on a programming abstraction called Protothreads. Protothreads is essentially a lightweight stackless thread-like construct, allowing highly efficient context switching.

A process is scheduled by an event-driven kernel after an event has been sent to the process, either from the kernel of from another process. Such events can be the result of a timer expiring, a sensor value changing, or a network packet having been received. Once scheduled, each process is responsible for yielding control back to the scheduler without executing for too long, which is typically done by waiting for an event. Alternatively, applications can also use the Multi-threading library, which supports a more traditional thread model with one stack per thread.

A number of example applications are provided under `examples` in the root directory.