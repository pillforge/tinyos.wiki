This page will be where notes about the MSP-EXP430 Experimenter board and the ongoing effort to port TinyOS to it will
reside.

The MSP-EXP430 board uses the MSP430F5529 microcontroller. This is regarded as a third generation MSP430 microcontroller
and is represented as the x5xxx family in TinyOS. The TinyOS fork we started with only supports x1xxx microcontrollers.
However, work has been done on the tinyprod repo to support x2xxx and x5xxx families.

Clock
=====
-   SMCLK and MCLK are generated from XT1CLK using the FLL. The current setup results in SMCLK = 8MHz.

LEDs
====

-   The board has red, yellow, and green LEDs on ports P1.0, P8.1, and P8.2 respectively. This is reflected in
    tos/platforms/exp430/hardware/leds/PlatformLedsC.nc

UART
====

-   The USB-Serial interface on the board seems to only support baud rates 9600 or lower, at least on Linux. Perhaps a 
    driver issue.
-   The default baud rate configuration assumes a UART input clock of 1MiHz (2^20 Hz). Our current setup is running at
    8MHz, thus the baud rate configuration needed to be updated. Instead of changing the default configuration struct in
    msp430usci.h a platform specific configuration was used. To accomplish this, the Msp430UsciConfigure interface was
    exported by the chip specific modules to the platform specific module PlatformSerialP.
-   The function printf can be used for writing debug messages via UART. You can use one of the SerialPrintfC or PrintfC 
    components. Note, however, that the PrintfC component also needs the SerialStartC component to be named in your app.

Flashing
========

According to [this](http://gitorious.org/openchronos/pages/Flashing) running the following makes the flashing process a
bit faster.

    $ echo "opt fet_block_size 1024" > ~/.mspdebug

