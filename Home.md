# Grbl_ESP32_TMC2130_Plotter_Controller Wiki

## Firmware

Use the master branch of [Grbl_ESP32](https://github.com/bdring/Grbl_Esp32).

Use the [tmc2130_pen.h](https://github.com/bdring/Grbl_Esp32/blob/master/Grbl_Esp32/Machines/tmc2130_pen.h) file as your machine definition file.

## Libraries

This project uses the [TMCStepper library](https://github.com/teemuatlut/TMCStepper). You will need to install that in your Arduino IDE.

## TMC2130 Drivers

You will need to use TMC2130 drivers in SPI mode. Many sold on Amazon, eBay and AliExpress are not in this mode. Most can be easily reworked by removing a jumper. The Fysetc 1.1 drivers should be OK, but you need all pins on the bottom.

* [Fysetc Wiki](https://wiki.fysetc.com/TMC2130/)
* [Watterott](https://learn.watterott.com/silentstepstick/)
