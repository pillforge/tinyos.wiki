This page will be where notes about the MSP-EXP430 Experimenter board and the ongoing effort to port TinyOS to it will
reside.

The MSP-EXP430 board uses the MSP430F5529 microcontroller. This is regarded as a third generation MSP430 microcontroller
and is represented as the x5xxx family in TinyOS. The TinyOS fork we started with only supports x1xxx microcontrollers.
However, work has been done on the tinyprod repo to support x2xxx and x5xxx families.

## Building
The make target for the experimenter board is exp430, thus the make command is:

    $ make exp430

## Clock

-   SMCLK and MCLK are generated from XT1CLK using the FLL. The current setup results in SMCLK = 8MHz.

## LEDs

-   The board has red, yellow, and green LEDs on ports P1.0, P8.1, and P8.2 respectively. This is reflected in
    tos/platforms/exp430/hardware/leds/PlatformLedsC.nc

## UART

-   The USB-Serial interface (eZ430 emulation) on the board only supports 9600 buad.
-   The default baud rate configuration assumes a UART input clock of 1MiHz (2^20 Hz). Our current setup is running at
    8MHz, thus the baud rate configuration needed to be updated. Instead of changing the default configuration struct in
    msp430usci.h a platform specific configuration was used. To accomplish this, the Msp430UsciConfigure interface was
    exported by the chip specific modules to the platform specific module PlatformSerialP.
-   The function printf can be used for writing debug messages via UART. You can use one of the SerialPrintfC or PrintfC
    components. Note, however, that the PrintfC component also needs the SerialStartC component to be named in your app.

## Flashing

### mspdebug


mspdebug can be used to program the EXP430 through the eZ430 emulation interface. The "POWER SEL" switch has to be on eZ
and the usb cable has to be connected to ezUSB. Additionally, mspdebug has to be installed on the host computer. On
ubuntu, assuming the correct repositories are set per the tinyos installation instructions, the command should be:

    $ sudo apt-get install mspdebug

To install an app onto the EXP430, run:

    $ make exp430 install mspdebug

Since mspdebug is used by default, the mspdebug part can be omitted.

According to [this](http://gitorious.org/openchronos/pages/Flashing) running the following makes the flashing process a
bit faster.

    $ echo "opt fet_block_size 1024" > ~/.mspdebug

### bsl5

The other option is bsl, which uses a bootloader that ships with the microcontroller. For the x5xxx family of MSP430 
microcontrollers, USB is uses instead of UART. Hence, tos-bsl does not support our chip. Instead, a new tool, 
    [python-msp430-tools](http://pythonhosted.org/python-msp430-tools/), is used. To install this tool:

    $ bzr branch lp:~stanhu/python-msp430-tools/msp430-fixes
    $ pip install --user ./msp430-fixes

This will install to ~/.local folder.

**NOTE:** This package has it's own msp430-gdb which conflicts with the msp430 toolchain. In order to use the correct 
msp430-gdb, the msp430-gdb in ~/.local/bin must be renamed. The renaming does not seem to affect the functionality we 
need from python-msp430-tools.

To communicate directly to the MSP430 chip in bsl mode, the "POWER SEL" mode has to be set to LDO and a usb cable must 
be plugged to the port labeled "5529 USB".

There is a sequence of actions that puts the MSP430 in bsl mode. These are detailed in the datasheets, but for the 
EXP430 board, the BSL button has to be pressed during reset or power up.

## ADC

Only platform specific modifications (pin definitions) were necessary to get the ADC to work.

