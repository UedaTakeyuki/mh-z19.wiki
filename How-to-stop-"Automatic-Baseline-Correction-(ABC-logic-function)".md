# Automatic Baseline Correction (ABC) on MH-Z19
According to [data sheet](https://www.winsen-sensor.com/d/files/infrared-gas-sensor/mh-z19b-co2-ver1_0.pdf), the model "B" of MH-Z19 sensor module has  **ABC**(Automatic Baseline Correction) as follows:

* Automatically calibrate as 400ppm in every 24 hours.
* This feature set **ON** before delivery.

# Problem
In case using this module in the closing room, the CO2 concentration value can be over 1000ppm. ABC logic might be cause in these room.

# How to stop ABC functionality with this library.

