A number of example applications for Contiki-NG are provided under `examples` in the root directory. In this tutorial, we will show how the `hello-world` example works. This classic programming example will just print "Hello, World!" to the serial port. It illustrates how processes are defined, and how to make sure that the operating system automatically starts a process after booting up.

# Running the example

Type the following commands in a shell to run the example in native mode, i.e., directly in on your workstation.

```shell
cd examples/hello-world
make TARGET=native
./hello-world.native
```

To run it on an IoT device such as the Zolertia RE-Mote, you can instead run the following shell commands.

```shell
make TARGET=zoul hello-world.upload login
```

This will first program the IoT device with the compiled system firmware, and the connect to the first available serial port. Note that you may have to make arrangements in your OS to give permission to your user to access a particular serial port.

To connect to a specific serial port (e.g., `/dev/ttyUSB3`), change the above command to

```shell
make TARGET=zoul MOTES=/dev/ttyUSB3 hello-world.upload login
```

When running the example, you should first see the Contiki-NG boot messages and then a line with the string "Hello, world". After that, the system will continue to run, but you will not receive any user application output. Once the only remaining user application process has exited, it will mainly be the network stack that continues to generate system activity, and it will not print anything unless debugging has been enabled.

# Examining the implementation

The whole Hello-World application can be written in the C programming language as follows.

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

Applications in Contiki-NG are implemented using processes, which are based on a programming abstraction called Protothreads. Protothreads is essentially a lightweight stackless thread-like construct, allowing highly efficient context switching.

A process is first declared as follows.

```c
PROCESS(hello_world_process, "Hello world process");
```

In the declaration, the identifier `hello_world_process` will be used to refer to the process in the source code. The string "Hello world process" is used to describe the process, for instance in a process list output. Once the process has been declared, it has to be started either automatically at boot time, or manually through a call to the `process_start()` function. In our example, we will start it automatically by defining an autostart list of processes, in this case containing just our hello-world process:

```c
AUTOSTART_PROCESSES(&hello_world_process)
```

After declaring our processes and putting it in the autostart list, it is time to move to the actual implementation of the process, which at the top level consists of a process thread. The following line marks the start of the process.

```c
PROCESS_THREAD(hello_world_process, ev, data)
```

The `PROCESS_THREAD` macro takes three arguments: 1) The process identifier, 2) An event identifier, and 3) a pointer to an opaque argument for the event. The name of the first argument can be changed to reflect the process that is being implemented, whereas the `ev` and `data` variable names are typically kept for each process implementation,
partly because some code has historically depended on these names being the same.

A process is scheduled by an event-driven kernel after an event has been sent to the process, either from the kernel of from another process. Such events can be the result of a timer expiring, a sensor value changing, or a network packet having been received. Once scheduled, each process is responsible for yielding control back to the scheduler without executing for too long, which is typically done by waiting for an event. Alternatively, applications can also use the Multi-threading library, which supports a more traditional thread model with one stack per thread.

In our example, the process terminates directly after being scheduled for the first time. In other words, we do not wait for any event except for the `PROCESS_EVENT_INIT` and `PROCESS_EVENT_EXIT`, which we receive when starting (`PROCESS_BEGIN()`) and stopping the process (`PROCESS_END()`). In the next examples, we will take a look at some more advanced processes, involving different event handlers and networking functionality.