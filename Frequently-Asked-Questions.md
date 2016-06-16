### What targets are currently supported?

The Black Magic probe currently supports ARMv6 and ARMv7M architecture targets, specifically Cortex-M0, Cortex-M3 and Cortex-M4.
Any device with these cores should work with possibly the exception flash memory programming.

Memory map and flash programming are supported for these specific implementations:
* ST Microelectronics: STM32F1xx, STM32F2xx, STM32F4xx.
* NXP: LPC8xx, LPC11xx, LPC43xx
* Atmel: SAM3N, SAM3X, SAM D20
* Nordic: nRF51 
* Luminary Micro / TI: LM3Sxxxx

### Where can I get the hardware?

The official Black Magic Probe from Black Sphere Technologies is available from these distributors in alphabetical order:
 * DE: [1BitSquared Germany](http://1bitsquared.de/products/black-magic-probe)
 * NZ / AU: [Greenstage](http://shop.greenstage.co.nz/product/black-magic-debug-probe)
 * USA: [1BitSquared US](http://1bitsquared.com/collections/frontpage/products/black-magic-probe) Now the new BMPM V2
 * USA: [Tag-Connect](http://www.tag-connect.com/BSD)
 * USA: [Transition Robotics](http://transition-robotics.com/products/black-magic-probe-mini)

### Are the schematics available in PDF?
 * [Black Magic Probe Mini](https://github.com/blacksphere/blackmagic/wiki/files/blackmagic_mini.pdf)
 * [Original Black Magic Probe](https://github.com/blacksphere/blackmagic/wiki/files/blackmagic-1.0.pdf)

### What are those connectors?
The JTAG/SWD connector is FTSH-105-01-F-DV-K from Samtec ([From Digi-key](http://www.digikey.com/product-detail/en/FTSH-105-01-F-DV-K/FTSH-105-01-F-DV-K-ND/2649974)).

The UART connector is Molex PicoBlade 0532610471. ([From Digi-key](http://www.digikey.com/product-detail/en/0532610471/WM7622CT-ND/699109)).

### Are binary firmware images available for download?

Automatically built firmware images for the official hardware are [here](http://blacksphere.co.nz/builds/).

### How can I access memory mapped I/O from GDB?

The peripheral registers are not included in the memory map provided to GDB.
It is suggested that you add the command `set mem inaccessible-by-default off` to
your '.gdbinit' file.  That will allow you to access addresses outside of
the memory map.  It will treat anything outside of the memory map as
RAM.
