# Grbl_ESP32_TMC2130_Plotter_Controller Wiki

## Firmware

The [master branch of the firmware](https://github.com/bdring/Grbl_Esp32/tree/TMC2130_Test) now has TMC2130 support.

**Note:** Ignore this warning you might when compiling the firmware "_WARNING: library TMCStepper claims to run on avr architecture(s) and may be incompatible with your current board which runs on esp32 architecture(s)._" 

## Libraries

This project uses the [TMCStepper library](https://github.com/teemuatlut/TMCStepper). You will need to install that in your Arduino IDE.

## TMC2130 Drivers

You will need to use TMC2130 drivers in SPI mode. Many sold on Amazon, eBay and AliExpress are not in this mode. Most can be easily reworked by removing a jumper. The Fysetc 1.1 drivers should be OK, but you need all pins on the bottom.

* [Fysetc Wiki](https://wiki.fysetc.com/TMC2130/)
* [Watterott](https://learn.watterott.com/silentstepstick/)
