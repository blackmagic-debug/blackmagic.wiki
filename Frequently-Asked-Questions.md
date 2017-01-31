### What targets are currently supported?

The Black Magic probe currently supports ARMv6-M and ARMv7-M architecture targets, specifically Cortex-M0, Cortex-M3 and Cortex-M4.
Any device with these cores should work with possibly the exception flash memory programming.

Memory map and flash programming are supported for these specific implementations:
* `efm32.c`: Silicon Labs EFM32, EZR32
* `kinetis.c`: Freescale Kinetis KL25, KL27, KL02
* `lmi.c`: Texas Instruments: LM3S, TM4C
* `lpc11xx.c`: NXP LPC8xx, LPC11xx
* `lpc15xx.c`: NXP LPC15xx
* `lpc43xx.c`: NXP LPC43xx
* `nrf51.c`: Nordic nRF51, nRF52
* `sam3x.c`: Atmel SAM3N, SAM3X, SAM3S, SAM3U, SAM4S
* `sam4l.c`: Atmel SAM4L
* `samd.c`: Atmel SAM D20, D21
* `stm32f1.c`: ST Microelectronics STM32F0, STM32F1, STM32F3
* `stm32f4.c`: ST Microelectronics STM32F2, STM32F4, STM32F7
* `stm32l0.c`: ST Microelectronics STM32L0, STM32L1
* `stm32l4.c`: ST Microelectronics STM32L4

There is experimental support for Cortex-A (ARMv7-A architecture).  This is being used with success on Xilinx Zynq-7000 SoC (Dual-core Cortex-A9) and Raspberry Pi 2 (Quad-core Cortex-A7).


### Where can I get the hardware?

Back us on [Kickstarter](https://www.kickstarter.com/projects/esden/1bitsy-and-black-magic-probe-demystifying-arm-prog)!

The official Black Magic Probe hardware is available from these distributors in alphabetical order:
 * DE: [1BitSquared Germany](http://1bitsquared.de/products/black-magic-probe) Black Magic Probe V2
 * NZ / AU: [Greenstage](http://shop.greenstage.co.nz/product/black-magic-debug-probe)
 * USA: [1BitSquared US](http://1bitsquared.com/collections/frontpage/products/black-magic-probe) Black Magic Probe V2
 * USA: [Hackerwarehouse](http://hackerwarehouse.com/product/black-magic-probe-v2/) Black Magic Probe V2
 * USA: [Tag-Connect](http://www.tag-connect.com/BSD)
 * USA: [Transition Robotics](http://transition-robotics.com/products/black-magic-probe-mini)

### Are the schematics available in PDF?
 * [Black Magic Probe Mini v2](https://github.com/blacksphere/blackmagic/wiki/files/bmpm_v2_0f_schematic.pdf)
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

### It's annoying to look up an always-changing device name on Linux.

Create a file named `/etc/udev/rules.d/99-blackmagic.rules` with the following contents:

    # Black Magic Probe
    # there are two connections, one for GDB and one for uart debugging
      SUBSYSTEM=="tty", ATTRS{interface}=="Black Magic GDB Server", SYMLINK+="ttyBmpGdb"
      SUBSYSTEM=="tty", ATTRS{interface}=="Black Magic UART Port", SYMLINK+="ttyBmpTarg"

Then unplug / replug the probe, or restart the computer.

Now you can access the probe at the stable names `/dev/ttyBmpGdb` and `/dev/ttyBmpTarg`.

### I want to connect to a Black Magic Probe on another machine.

You can use stty and netcat.  On the machine with the probe connected, make a little TCP server on port 2000 with these commands:

    stty -F /dev/ttyBmpGdb raw -onlcr -iexten -echo -echoe -echok -echoctl -echoke
    nc -kl 2000 > /dev/ttyBmpGdb < /dev/ttyBmbGdb

In gdb on the remote machine, connect with `target extended-remote hostname:2000` where `hostname` is the name or IP address of the machine running the probe.

### Why is XXX not supported?

In most cases because they use different specifications of JTAG debug ports. We currently only support ADIv5 devices.

### Why is Raspberry Pi 1 not supported?

Because it is an old ARM TDMI architecture, that is not compitable with ADIv5. (if you want to work on adding support for this contact us on [Gitter](https://gitter.im/blacksphere/blackmagic) we have some sample code that needs work, if you want to dig deep into protocol spec sheets this is a project for you. :) )

### Why is Raspberry PI 3 not supported?

Because it is a 64Bit chip. We are working on adding 64bit support but it is not trivial. If you want to help with that contact us on [Gitter](https://gitter.im/blacksphere/blackmagic).

### Why is Beagle Bone Black not supported?

Because Texas Instruments.... but we are working on it. :) If you want to help with that contact us on [Gitter](https://gitter.im/blacksphere/blackmagic).  See [issue #166](https://github.com/blacksphere/blackmagic/issues/166) for details.
