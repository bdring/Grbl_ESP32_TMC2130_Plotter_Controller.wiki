# Grbl_ESP32_TMC2130_Plotter_Controller Wiki

## Firmware

currently you need to use [this branch of the firmware](https://github.com/bdring/Grbl_Esp32/tree/TMC2130_Test). I hope to pull the feature into the master branch in the future.

## Libraries

This project uses the [TMC2130Stepper library](https://github.com/teemuatlut/TMC2130Stepper). You will need to install that in your Arduino IDE.

## TMC2130 Drivers

You will need to use TMC2130 drivers in SPI mode. Many sold on Amazon, eBay and AliExpress are not in this mode. Most can be easily reworked by removing a jumper. The Fysetc 1.1 drivers should be OK, but you need all pins on the bottom.

* [Fysetc Wiki](https://wiki.fysetc.com/TMC2130/)
* [Watterott](https://learn.watterott.com/silentstepstick/)
