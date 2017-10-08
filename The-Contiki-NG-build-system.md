The Contiki-NG build system is designed to compile a full system image to a variety of hardware platforms. The system image includes both the application code and the Contiki-NG Operating System code.

The example project in `examples/hello-world/` shows how the Contiki-NG build system works. The Makefile is shown below:
```
CONTIKI = ../..
all: hello-world
include $(CONTIKI)/Makefile.include
```
First, the location of the Contiki-NG source code tree is given by defining the `CONTIKI` variable. Next, the name of the application is defined. Finally, the system-wide `Makefile.include` is included.

By running `make` from this directory, the `hello-world` system will be build for the default target: `native`. The `native` target is a special platform that builds Contiki-NG as a program able to run on the development system (e.g. Linux). Just run the file `hello-world.native` after compiling it.

To compile the hello-world application for a different platform, use the flag `TARGET`, e.g. with `TARGET=cc2538dk`. To avoid having to type `TARGET=` every time make is run, it is possible to run `make TARGET=sky savetarget` to save the selected target as the default target platform for subsequent invocations of make. A file called `Makefile.target` containing the currently saved target is saved in the project's directory. On some platforms, an additional `BOARD` is necessary to further specify what board Contiki-NG is to be deployed on.

# Makefiles used in the Contiki-NG build system

The Contiki-NG build system is composed of a number of Makefiles. These are:

* `Makefile`: the project's makefile, located in the project directory.  This Makefile can define in the `MODULES` variable a list of modules that should be. It can also configure the Contiki-NG networking stack (see https://github.com/sics-iot/contiki/wiki/The-Contiki-NG-configuraiton-system).
* `Makefile.include`: the system-wide makefile, located in the root of the source tree. When make is run, `Makefile.include` includes the `Makefile.$(TARGET)` as well as all makefiles for the modules in the `MODULES` list (which is specified by the project's Makefile).
* `Makefile.$(TARGET)` (where `$(TARGET)` is the name of the platform that is currently being built): rules for the specific platform, located in the platform's subdirectory in the `arch/platform` directory. It contains the list of C files that the platform adds to the Contiki-NG system. This list is defined by the `CONTIKI_TARGET_SOURCEFILES` variable. The `Makefile.$(TARGET)` also includes the `Makefile.$(CPU)` from the `arch/cpu/$(CPU)/` directory.
* `Makefile.$(CPU)` (where `$(CPU)` is the name of the CPU or microcontroller architecture used on the platform for which Contiki-NG is built): rules for the CPU architecture, located in the CPU architecture's subdirectory in the `arch/cpu/` directory. It typically contains definitions for the C compiler used for the particular CPU.
* `Makefile.$(MODULE)` (where `$(MODULE)` is the name of a module in the `os` directory): optional, module-specific makefile rules.


