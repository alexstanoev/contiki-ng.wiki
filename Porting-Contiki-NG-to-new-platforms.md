This page provides a basic guide on how to port Contiki-NG to a new hardware device. The guide assumes that your device is an IoT-type device with the following characteristics:

* A microcontroller (e.g. Arm Cortex, msp430- or avr-based), plus on-chip peripherals (such as UART, SPI, I2C, DMA...)
* A radio (either integrated on the same chip as your MCU, or on a separate chip). This can be e.g. a standard IEEE 802.15.4 radio operating at the 2.4GHz band, a sub-ghz radio, or (soon) a BLE radio.
* Various off-chip peripherals, e.g. LEDs, buttons, sensors.

This guide assumes that you understand the basics of the C programming language and of GNU make. It also assumes that you are familiar with the basics of the Contiki-NG build system, especially the concepts of `TARGET` and `BOARD`.

# Port Contiki-NG to your board and MCU
In a nutshell, creating a Contiki-NG port involves the following steps:

* Developing drivers and other arch-specific modules
* Extending the build system so it can build Contiki-NG for your hardware
* Writing some examples
* Adding some compile tests for your port
* Creating API docs and guides

## Write your drivers and extend the build system
When porting, your hardware will largely fall within one of the following three categories:

* Your board is a variant of one of the boards already supported (low porting effort)
* Your CPU is supported, but your board is otherwise very different to existing ones
* Your hardware is powered by a non-supported CPU (most effort)

We will discuss each of those categories separately, in ascending order of porting effort required.

### Variant of supported board
Let's assume that your device is a variant of a board that is already supported by Contiki-NG.

### Your CPU is already supported

### Your CPU is not supported

## Create some examples

## Add travis tests

## Add documentation

# Some common good practice
Try to avoid code duplication as much as possible. If a source file already exists that does what you need, try to compile it in-place instead of creating a copy of it. If the original source file does almost, but not quite, what you need to do, it is better to recommend modifications to the original file, instead of creating a copy. This is true for platform drivers, but also for examples. In the latter case, Contiki-NG provides mechanisms to write cross-platform examples that only require minor extensions to use on new devices. Before copying an entire example directory, make sure your goal cannot be achieved by extending an existing one.