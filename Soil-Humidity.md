<p align="center">
<img src="https://github.com/MarkSherstan/Quick-Projects/blob/master/soilHumidity/resources/coverPhoto2.png" width="300">
</p>

# Soil Humidity Classifier
Program and hardware setup for determining the soil humidity levels in various house hold plants. Also used as a project to test the basic functionality of PlatformIO instead of the Arduino IDE.

## Usage
Build and upload with PlatformIO or copy and paste `\src\main.cpp` excluding the `#include <Arduino.h>` header into Arduino IDE and compile as normal. Hardware setup can be viewed at the bottom of this page. 

The 7 segment display values correspond to the relative humidity. For example 1 indicates 0-10% relative humidity, 2 indicates 10-20% relative humidity, etc... For greater than 90% relative humidity the decimal point will flash.

## Specs and Data Sheets
Sensor purchased from [Banggood](https://www.banggood.com/5Pcs-Soil-Humidity-Sensor-Hygrometer-Measure-Module-For-Arduino-AVR-p-1046991.html?rmmds=buy&cur_warehouse=CN) with the following information:

* Supply voltage: 3.3V or 5V
* Operating current: less than 20mA
* Output voltage: 0-2.3V (2.3V is completely immersed in water)
* Sensor type: Analog Output

## Case
The top of the case was modified from [this](https://www.thingiverse.com/thing:994827) model on Thingiverse. CAD files can be found in the `/resources/case` directory.  

## Wiring schematic
<p align="center">
<img src="https://github.com/MarkSherstan/Quick-Projects/blob/master/soilHumidity/resources/wiringDiagram.png" width="500">
</p>

## Photo
<p align="center">
<img src="https://github.com/MarkSherstan/Quick-Projects/blob/master/soilHumidity/resources/coverPhoto1.png" width="500">
</p>
