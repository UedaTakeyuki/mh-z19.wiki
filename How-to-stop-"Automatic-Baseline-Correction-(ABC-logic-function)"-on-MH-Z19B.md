# Automatic Baseline Correction (ABC) on MH-Z19

According to [data sheet](https://www.winsen-sensor.com/d/files/infrared-gas-sensor/mh-z19b-co2-ver1_0.pdf), the model "B" of MH-Z19 sensor module has  **ABC**(Atutomatic Baseline Correction) as follows:

* Automatically calibrate as 400ppm in every 24 hours.
* This feature set **ON** before delivery.

# Problem

This feature could work fine in case the CO2 concentration value of open air is stably 400ppm.
But as it is,

* First of all, 
![](https://www.data.jma.go.jp/ghg/data/kanshi/co2map/pcone/201613_01_01.gif)

* The CO2 concentration value of open air is sensitive to the effect of **activities of the plants**, seasonally it **get lower in summer** due to vigorous plants photosynthesis and **getting higher in winter**.

* The CO2 concentration value of open air rise continuously. Recent value is **more higher than 400ppm** even in winter. 

You can refer the observation report of CO2 concentration by Japanese Meteorological Agency at [hire](https://ds.data.jma.go.jp/ghg/kanshi/ghgp/co2_trend.html).
![](https://ds.data.jma.go.jp/ghg/kanshi/ghgp/atmosphericco2.png)
You can see in above chart that the value in summer on 2017 is about 400ppm but it get sprint up **about 420ppm in winter**.

In other words, **even under open air**, ABC functionality has possibility to increase error of measurement in every 24 hour.

# How to stop ABC functionality with this library.
