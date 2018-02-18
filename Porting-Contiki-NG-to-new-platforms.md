This page provides a basic guide on how to port Contiki-NG to a new hardware device. The guide assumes that your device is an IoT-type device with the following characteristics:

* A microcontroller (e.g. Arm Cortex, msp430- or avr-based), plus on-chip peripherals (such as UART, SPI, I2C, DMA...)
* A radio (either integrated on the same chip as your MCU, or on a separate chip). This can be e.g. a standard IEEE 802.15.4 radio operating at the 2.4GHz band, a sub-ghz radio, or (soon) a BLE radio.
* Various off-chip peripherals, e.g. LEDs, buttons, sensors.

This guide assumes that you understand the basics of the C programming language and of GNU make. It also assumes that you have already familiarised yourself with the basics of the Contiki-NG build system, especially the concepts of `TARGET` and `BOARD`.

# Port Contiki-NG to your board and MCU
In a nutshell, creating a Contiki-NG port involves the following steps:

* Developing drivers and other arch-specific modules
* Extending the build system so it can build Contiki-NG for your hardware
* Writing some examples
* Adding some compile tests for your port
* Creating API docs and guides

## Write your drivers and extend the build system
Your porting effort will fall inside one of the categories below:

* Your hardware is powered by a CPU that is already supported (lower porting effort)
* Your hardware is powered by a non-supported CPU (higher porting effort)

We will discuss each of those categories separately, in ascending order of porting effort required.

### CPU already supported
Let's assume that your device is powered by a CPU that is already supported by Contiki-NG, for example the CC2538 r 

Let's assume that your device is a variant of a board that is already supported by Contiki-NG, but features an additional one or two off-chip peripherals. For example, you developed 

### MCU not supported
This requires the most effort, since you will need to add support for your MCU and on-chip peripherals first. Let's assume that your MCU is called `my-new-mcu`.

* Create a directory under `arch/cpu/` and name it `my-new-mcu`.
* Under `arch/cpu/my-new-mcu`, create the following files:
  * `Makefile.my-new-mcu`: This is where you will explain to the build system how to build firmware images suitable for your MCU.
  * `my-new-mcu-conf.h`: This is where you will put MCU-specific macros that users are expected to be able to modify.
  * `my-new-mcu-def.h`: This is where you will put MCU-specific macros that users should _not_ modify.
  * `doxygen-group.txt`. This is where you will define where your CPU code's documentation will be located in the API doc structure. See for example `arch/cpu/cc2538/doxygen-group.txt`

#### Configure the build system
If your MCU is cortex-based, the Contiki-NG tree already contains a lot of re-usable 

## Create some examples
You will likely want your users to be able to use some of the existing Contiki-NG platform-independent examples on your device. For those examples, either make sure they run off-the-shelf, or extend them accordingly. If you want an existing example to do something slightly different on your hardware, _do not_ create a copy of the entire example in a separate directory. It is always better to change the examples so it can provide for platform-specific extensions. For some ideas of how this can be achieved, see the `rpl-border-router`, `sensniff` and `slip-radio` examples.

You will also likely want your users to use examples the fully expose your platform's features (e.g. sensors). Under `examples/platform-specific`, create a sub-directory with the same name as your target's name and create such examples therein. Examples in this location are expected to contain any amount of platform-specific code.

## Add travis tests

## Add documentation
if you are not planning to release the port then this section is of little relevance. However, if you _are_ planning to release your port and especially if you wish for it to be considered for upstream merge, you will be expected to provide the following:

* A basic how-to page on the wiki, similar to those listed under [The Contiki-NG platforms](https://github.com/contiki-ng/contiki-ng/wiki#the-contiki-ng-platforms). Make sure to name a long-term maintainer.
* README files in platform-specific examples.
* API docs (doxygen) for new code modules that you may develop as part of your porting work. This is especially true if you are providing code that is likely to be used by other platform developers. As a bare minimum, you will be expected to document all non-static functions and their arguments, enums and configuration defines. Make sure to also document semantics: For example, don't just say that the argument `foo` can take values `true` or `false`, but also describe the function's expected behaviour for each of those two cases.

If you are planning to contribute your port for inclusion, please also make sure to read "New platforms" in the [Contributing page](https://github.com/contiki-ng/contiki-ng/wiki/Contributing#new-platforms).

# Some common good practice
## Observe the code style convention
If you are planning to contribute your port for inclusion, make sure you observe the code style and naming convention described in the [respective wiki page](https://github.com/contiki-ng/contiki-ng/wiki/Code-style). 

## Avoid code duplication
Try to avoid code duplication as much as possible. If a source file already exists that does what you need, try to compile it in-place instead of creating a copy of it. If the original source file does almost, but not quite, what you need to do, it is better to recommend modifications to the original file, instead of creating a copy. This is true for platform drivers, but also for examples. In the latter case, Contiki-NG provides mechanisms to write cross-platform examples that only require minor extensions to use on new devices. Before copying an entire example directory, make sure your goal cannot be achieved by extending an existing one.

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