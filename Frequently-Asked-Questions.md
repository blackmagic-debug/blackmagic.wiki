### What targets are currently supported?

The Black Magic probe currently supports ARMv6 and ARMv7M architecture targets, specifically Cortex-M0, Cortex-M3 and Cortex-M4.
Any device with these cores should work with possibly the exception flash memory programming.

Memory map and flash programming are supported for these specific implementations:
* ST Microelectronics: STM32F1xx, STM32F2xx, STM32F4xx.
* NXP: LPC8xx, LPC11xx, LPC43xx
* Atmel: SAM3N, SAM3X
* Nordic: nRF51 
* Luminary Micro / TI: LM3Sxxxx

### How can I access memory mapped I/O from GDB?

The peripheral registers are not included in the memory map provided to GDB.
It is suggested that you add the command `set mem inaccessible-by-default off` to
your '.gdbinit' file.  That will allow you to access addresses outside of
the memory map.  It will treat anything outside of the memory map as
RAM.
