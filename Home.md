This is the wiki for this repository, this is a project for a Real-Time subject from the UPC-Facultat d'informàtica de Barcelona.

### Introduction
In this project I'm going to develop and test a real time OS for the raspberry Pi 3, that run pre-compiled tasks in a round robin scheduling. For this OS, we need code for:

* UART communication
* Interface to work with the GPIO pins
* Memory Management
* Timers and interrupts management
* Task management and scheduling
* Support for multicore.
* System calls for safety and efficiency usage of the hardware.

This concepts are designed in stages of development. This wiki contains information about my designs and some implementation details. Also, there is some information about the use of the compiler and emulator.

The right panel contains all the information, divided by the different stage of development. 
### Bibliography and reference
Some code is from the following repositories:

* In [Matyukevich repository](https://github.com/s-matyukevich/raspberry-pi-os) there is a design for a Raspberry pi general purpose OS.

* The [bztsrc repository](https://github.com/bztsrc/raspi3-tutorial) contains some OS concepts.

In the other hand, the round robin scheduling implementation is from [ZeOS](https://github.com/MisterBigThor/so2FIB), a OS designed and developed for a subject int UPC-Facultat d'informática de Barcelona.
