# Introduction
In this project I'm going to develop and test a real time OS that run pre-compiled tasks in a round robin scheduling. For achieve this, we need some configuration for:

* UART communication

* API to work with the GPIO pins

* Memory Managment

* Timers and interrupts managment

* Task managment and scheduling

* Support for multicore.

This wiki contains the documentation of the code in the repo, divided in the differents stages of development. Also, there is some information about my compiler and emulator.
# Stages of development

### [Hello world!](/00_helloWorkd/hw.md)

### [UART and GPIO](/01_UART/uart.md)

### [Multicore](/02_MULTICORE/multicore.md)

### [Entry the OS](/03_ENTRY/entry.md)

### [Scheduling](/04_SCHED/sched.md)

### [Userland](/04_SCHED/sched.md)
# Bibiliograpy and reference
Some code is from the following repositories:

* [Matyukevich repo](https://github.com/s-matyukevich/raspberry-pi-os) there is a design for a Raspberry pi general porpuse OS.

* [bztsrc repo](https://github.com/bztsrc/raspi3-tutorial) contains some OS concepts.

In the other hand, the round robin scheduling implementation is from [ZeOS-SO2](https://github.com/MisterBigThor/so2FIB), a OS designed and developed for a subject int UPC-Facultat Informatica de Barcelona.
