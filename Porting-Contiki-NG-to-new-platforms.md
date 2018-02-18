This page provides a basic guide on how to port Contiki-NG to a new hardware device. The guide assumes that your device is an IoT-type device with the following characteristics:

* A microcontroller (e.g. Arm Cortex, msp430- or avr-based), plus on-chip peripherals (such as UART, SPI, I2C, DMA...)
* A radio (either integrated on the same chip as your MCU, or on a separate chip). This can be e.g. a standard IEEE 802.15.4 radio operating at the 2.4GHz band, a sub-ghz radio, or (soon) a BLE radio.
* Various off-chip peripherals, e.g. LEDs, buttons, sensors.

This guide assumes that you understand the basics of the C programming language and of GNU make. It also assumes that you have already familiarised yourself with the basics of the Contiki-NG build system, especially the concepts of `TARGET` and `BOARD`.

# Port Contiki-NG to your board and MCU
In a nutshell, creating a Contiki-NG port involves the following steps:

* [Adding support for your CPU](#cpu-code). Simply speaking, this means adding support for everything that happens _inside_ your device's main chip. If your CPU is already supported, you can skip to the next step.
  * Developing drivers and arch-specific modules for your CPU.
  * Extending the Contiki-NG build system for your CPU.
* [Adding support for your platform](#platform-code). Simply speaking, this means adding support for everything that happens _outside_ your device's main chip (e.g. LEDs, buttons, sensors).
  * Developing drivers and arch-specific modules for your platform.
  * Extending the Contiki-NG build system for your platform.
* [Writing some examples](#create-some-examples).
* [Adding some compile tests](#add-travis-tests) for your port.
* [Creating API docs and guides](#add-documentation).

### CPU code
This requires the most effort, since you will need to add support for your MCU and on-chip peripherals first. Let's assume that your MCU is called `my-new-mcu`.

* Create a directory under `arch/cpu/` and name it `my-new-mcu`.
* Under `arch/cpu/my-new-mcu`, create the following files:
  * `Makefile.my-new-mcu`: This is where you will explain to the build system how to build firmware images suitable for your MCU.
  * `my-new-mcu-conf.h`: This is where you will put MCU-specific macros that users are expected to be able to modify.
  * `my-new-mcu-def.h`: This is where you will put MCU-specific macros that users should _not_ modify.
  * `doxygen-group.txt`: This is where you will define where your CPU code's documentation will be located in the API doc structure. See for example `arch/cpu/cc2538/doxygen-group.txt`

#### Configure the build system
In all cases, your `Makefile.my-new-mcu` will need to specify your CPU-dependent source files that you will implement later. These are specified by appending to the `CONTIKI_SOURCEFILES` make variable. For example, after you have developed your CPU code, you are likely to end up with something like this:

```Makefile
### CPU-dependent source files
CONTIKI_CPU_SOURCEFILES += soc.c clock.c rtimer-arch.c uart.c watchdog.c

DEBUG_IO_SOURCEFILES += dbg-printf.c dbg-snprintf.c dbg-sprintf.c strformat.c

USB_SOURCEFILES += usb-core.c cdc-acm.c usb-arch.c usb-serial.c cdc-acm-descriptors.c

### This is what will actually instruct the system to build all of the above
CONTIKI_SOURCEFILES += $(CONTIKI_CPU_SOURCEFILES) $(DEBUG_IO_SOURCEFILES)
CONTIKI_SOURCEFILES += $(USB_SOURCEFILES)

```

If your MCU is cortex-based, you are very likely going to be able to use the existing CM3/CM4 build infrastructure. This could be as simple as including our CM3- or CM4-specific `Makefile` at the end of your `Makefile.my-new-mcu`. For example, if your MCU is a CM3:
```Makefile
include $(CONTIKI)/arch/cpu/arm/cortex-m/cm3/Makefile.cm3
```
This will automatically do most of the things you need to do to build Contiki-NG for CM3- or CM4-based systems. It will configure build targets, the toolchain and some common `CFLAGS` and `LDFLAGS`. You can always append to those in your Makefile. 

If your MCU is _not_ cortex-based, you have additional work to do. You will at least need to:
* Specify your toolchain name and location by providing values for the `CC`, `LD` etc make variables.
* Specify `CFLAGS`, `LDFLAGS` etc in order to build for your MCU.
* Provide a compile rule. Here you have two options, either to use the rule in the top-level `Makefile.include` or create your own rule. To do the latter, you will have to set `CUSTOM_RULE_C_TO_OBJECTDIR_O = 1` in your Makefile.
* Provide a link rule. Here you have two options, either to use the link rule in the top-level `Makefile.include` or create your own link rule. To do the latter, you will have to set `CUSTOM_RULE_LINK = 1` in your Makefile.

Generally-speaking, a `Makefile.my-new-mcu` will be very different for different MCUs and its impossible to provide an exhaustive guide of what needs to go in it, this largely depends on your requirements. As a rule of thumb, try to re-use existing build infrastructure where possible.

#### Develop MCU drivers
You will most likely need to start with code that initialises your MCU, followed by drivers to underpin the Contiki-NG timer infrastructure. As a bare minimum, you will need to provide:

* A source for the software clock. Commonly, you will create a `clock.c` file and implement the functions required by the clock API. You will also most likely need to implement an interrupt handler that will update the software clock counter each time your selected hardware clock source ticks. See `os/sys/clock.h` for the function prototypes.
* The arch-specific implementation of rtimers: This is likely to be in files named `rtimer-arch.[ch]`. See `os/sys/rtimer.h`

Once timing drivers are in place, you will most likely want to implement a driver such that your device can print debugging output for you. Again, this is very CPU-dependent, but the main objective here is to reach a stage where `printf` in the code results in some console output that you are able to see. In some cases this means you will need to implement a UART driver and provide an implementation of `putchar` that outputs bytes over the UART. If your toolchain provides implementations of `printf` and related functions you can choose to use them. Or you can have a look at our lightweight implementations under `cpu/arm/common/dbg-io` (despite the misleading `arm` part of the path, these are _not_ arm-specific). 

It is recommended to proceed with providing implementations of functions to manipulate the global interrupt flag. Have a look at the API in `os/sys/int-master.h`.

When you reach this stage you should have all the CPU code you need to run a simple `hello-world` [example][tutorial:hello-world] and a simple example that uses Contiki-NG's timers and events. You can continue with CPU drivers, or you can shift your attention to platform (off-chip) code ([previous section](#platform-code)).

With interrupt manipulation in place, your MCU will support generic mutexes and critical sections. Generic mutexes rely on disabling/re-enabling interrupts. If your MCU features mutex-related instructions, you can choose to provide a mutex implementation that exploit those instructions and therefore does not rely on disabling the global interrupt. Such functions are already provided for Cortex-M MCUs. You may also choose to provide MCU-specific memory barriers (again, already supported for Cortex-M processors, as well as for msp430).

The following steps really depend on your priorities. On most cases and depending on your requirements, you will want to consider developing the following drivers:

* A driver for your MCU's internal watchdog timer, if it has one (API in `os/dev/watchdog.h`).
* Drivers that will allow you to use external peripherals, for example SPI, I2C, ADC. HALs are not defined for those (yet!).
* A driver for your radio, if your MCU has on-chip radio capability. If it does, you will need to implement the arch-specific components of the API defined in `os/dev/radio.h`.
* A driver for your MCU's internal RNG, if it has one (API in `os/lib/random.h`)
* An implementation of the MCU-specific parts of the GPIO HAL (see `os/dev/gpio-hal`) for the API.
* Serial line input. Commonly, by extending your UART driver so it can receive characters from a console. This will enabled usage of the [Contiki-NG shell][tutorial:shell].

## Create some examples
You will likely want your users to be able to use some of the existing Contiki-NG platform-independent examples on your device. For those examples, either make sure they run off-the-shelf, or extend them accordingly. If you want an existing example to do something slightly different on your hardware, _do not_ create a copy of the entire example in a separate directory. It is always better to change the examples so it can provide for platform-specific extensions. For some ideas of how this can be achieved, see the `rpl-border-router`, `sensniff` and `slip-radio` examples.

You will also likely want your users to use examples the fully expose your platform's features (e.g. sensors). Under `examples/platform-specific`, create a sub-directory with the same name as your target's name and create such examples therein. Examples in this location are expected to contain any amount of platform-specific code.

## Add travis tests

## Add documentation
if you are not planning to release the port then this section is of little relevance. However, if you _are_ planning to release your port and especially if you wish for it to be considered for upstream merge, you will be expected to provide the following:

* A basic how-to page on the wiki, similar to those listed under [The Contiki-NG platforms][wiki-platforms]. Make sure to name long-term maintainers.
* README files in platform-specific examples.
* API docs (doxygen) for new code modules that you may have developed as part of your porting work. This is especially true if you are providing code that is likely to be used by other platform developers. As a bare minimum, you will be expected to document all non-static functions and their arguments, enums and configuration defines. Make sure to also document semantics: For example, don't just say that the argument `foo` can take values `true` or `false`, but also describe the function's expected behaviour for each of those two cases.

If you are planning to contribute your port for inclusion, please also make sure to read "New platforms" in the [Contributing page][wiki-contributing].

# Some common good practice

## Observe the code style convention
If you are planning to contribute your port for inclusion, make sure you observe the code style and naming convention described in the [respective wiki page][wiki-code-style]. 

## Avoid code duplication
Try to avoid code duplication as much as possible. If a source file already exists that does what you need, try to compile it in-place instead of creating a copy of it. If the original source file does almost, but not quite, what you need to do, it is better to recommend modifications to the original file, instead of creating a copy. This is true for platform drivers, but also for examples. In the latter case, Contiki-NG provides mechanisms to write cross-platform examples that only require minor extensions to use on new devices. Before copying an entire example directory, make sure your goal cannot be achieved by extending an existing one.

## Is it a CPU thing, or is it a platform thing?
Try to put the correct code module / configuration macro / Make code at the correct location. For example, if you introduce a user configuration macro that is likely to be applicable to all boards using the same CPU, put this macro in the respective file in your CPU directory, instead of the platform directory. In the long term, this will prevent duplication and make code easier to maintain.

## Do not add platform code in platform-independent files
Do _not_ wrap platform-specific code inside `#if` blocks in platform-independent code files (files under `os` and `examples`). Imagine for example the following snippet:

```C
static void
platform_independent_function(void)
{
  /* Do platform independent stuff */

#if CONTIKI_TARGET_MY_NEW_PLATFORM
  platform_foo_function();
#endif

  /* Do remaining platform independent stuff */
}
```

Even though we have some examples of this coding practice in the current code base, the practice is _strongly_ discouraged. The preferred way to achieve the same goal is situation-dependent; if you absolutely need to make a change of this nature and you are stuck as to how to achieve this in a portable fashion, don't hesitate to get in touch for advice.

# Support
Feel free to ask your porting questions in the "Developers" room on [gitter](https://gitter.im/contiki-ng).

[tutorial:hello-world]: https://github.com/contiki-ng/contiki-ng/wiki/Tutorial:-Hello,-World!
[tutorial:shell]: https://github.com/contiki-ng/contiki-ng/wiki/Tutorial:-Shell
[wiki-platforms]: https://github.com/contiki-ng/contiki-ng/wiki#the-contiki-ng-platforms
[wiki-code-style]: https://github.com/contiki-ng/contiki-ng/wiki/Code-style
[wiki-contributing]: https://github.com/contiki-ng/contiki-ng/wiki/Contributing#new-platforms