## Getting Started

The easiest way to get started is to use the existing CPU Map in cpu_map.h for this board named CPU_MAP_ESP32_TMC2130. Use that as the only CPU Map in config.h with #define CPU_MAP_ESP32_TMC2130

### Advanced

You can start playing with the features of the TMC2130 drivers by changing how the drivers are initialized in TMC2130.cpp. Only basic features are used right now, but it is a nice and quiet setup. [See the documentation](https://github.com/teemuatlut/TMC2130Stepper) of the library to see what you can change. The [TMC2130 datasheet](https://www.trinamic.com/fileadmin/assets/Products/ICs_Documents/TMC2130_datasheet.pdf) is also very helpful.

### More Advanced

If you want to try some cooler stuff like stall detection, go ahead. If you have questions, please ask them in the [issues section](https://github.com/bdring/Grbl_ESP32_TMC2130_Plotter_Controller/issues). I have a lot of experience with Grbl_ESP32, but only basic experience with the drivers.

