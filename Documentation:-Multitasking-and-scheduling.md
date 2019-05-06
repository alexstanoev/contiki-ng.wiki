Contiki-NG adopts the original Contiki's event-driven model with a cooperative multitasking style. Support for preemptive multithreading has been removed, which makes Contiki-NG strictly non-preemptive.

# Processes and Events
Applications in Contiki-NG are typically written by using the _Process_ abstraction. Processes are built on top of a lightweight threading library called [Protothreads](http://dl.acm.org/citation.cfm?id=1182811).

In a typical execution scenario, a process (or protothread) will idle until it receives an event. Upon event reception, the process will consume it by performing a corresponding chunk of work and it will then suspend its own execution until it receives the next event. Some example events are:

* The expiration of a timer,
* The reception of an incoming network packet,
* The reception of a message over the serial line,
* A user action, such as a button press,
* A sensor driver indicating that a new reading is available,
* A user-defined event.

Since the Contiki-NG scheduler is cooperative, it will never force a context switch between a running process (or protothread) to another. Therefore, for things to work correctly each running protothread needs to voluntarily return control to the scheduler once it has completed its task. It is thus important for developers to make sure that processes do not keep control for too much time and that long operations are split into multiple process schedulings, allowing such operations to resume at the point where they last stopped.

More information on how to implement processes and events can be found in [doc:processes].

# The Contiki-NG Scheduler and Event Dispatch

The Contiki-NG model uses two types of events: Asynchronous and Synchronous.

* Asynchronous events are put in a queue and get dispatched to the receiving process(es) in a round-robin fashion. An asynchronous event can be posted to a specific process, or it can be broadcast. In the latter case, the kernel will dispatch the event to all processes. There is no way to specify the order in which processes will receive a broadcast event.
* Synchronous events cause the receiving process to get scheduled immediately. This will normally cause the posting process' execution to stop until the receiving process has finished consuming the event, at which point the posting process resumes. Synchronous events cannot be broadcast.

Contiki-NG also supports a polling mechanism. A _poll_ is a specific type of high-priority, asynchronous event dispatched to a single receiving process (cannot be broadcast).

The kernel will schedule all polled processes before, as well as in-between asynchronous event dispatches. In the case of a broadcast event, polling will also happen between the dispatch of the event to two consecutive processes.

[doc:processes]: https://github.com/contiki-ng/contiki-ng/wiki/Documentation:-Processes-and-events