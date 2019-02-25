# Summary

Dispite of no mention in nether [MH-Z19](https://www.winsen-sensor.com/d/files/PDF/Infrared%20Gas%20Sensor/NDIR%20CO2%20SENSOR/MH-Z19%20CO2%20Ver1.0.pdf) nor [MH-Z19B](https://www.winsen-sensor.com/d/files/infrared-gas-sensor/mh-z19b-co2-ver1_0.pdf) official document, it is widely believed that the **TT** value on the responses of command 0x86 mentioned [document1](https://revspace.nl/MHZ19#Command_0x86_.28read_concentration.29) might be related to ambient temperature. But, verification of this value with other thermal sensor shows random mismatch of the value.

IMHO, it might be just **intermediate temperature value from infrared heater & thermal sensor pair for CO2 concentration measuring** and it might **not related to the ambient temperature**.

# The Principal of how to measure CO2 concentration.
The principal of measuring CO2 concentration is called **NDIR(Nondispersive Infrared)**, this is based that **CO2 absorb the thermal infrared ray**. Unlike the near-infrared, which wave-length is near visible light and used to remote controller device, there are neither inexpensive diode emit heat infrared nor sensor detect it.  Instead, **a pair of infrared heater and thermal sensor** is used in place of emission diode & detector because infrared heater emit heat infrared and this conduct heat from emitter to the object as the name indicate. The figure 1 of [document2](https://www.analog.com/en/analog-dialogue/articles/complete-gas-sensor-circuit-using-nondispersive-infrared.html) might be informative to grasp intuitive understanding.

# The random mismatch between TT value and other thermal sensor value.
The observed mismatch are random. [document1](https://revspace.nl/MHZ19#Command_0x86_.28read_concentration.29) suggest that
"TT is the temperature in degrees Celcius, plus 40". But [rzarajczyk](https://github.com/rzarajczyk) reported this conversion value shows **higher value than real room temperature** as 29-30℃ where actual temperature is 22℃. 
Despite, in my observation, it shows **lower value than real room temperature** as 21℃ even the temperature measured by dht22 shows 24℃ (In fact, the room was something like the latter at that time).

# Conclusion
I guess that the **TT** value might may **NOT** be related to the **ambient temperature**, but might be the thermal sensor value near the infrared heater for measuring CO2 concentration.

# references
1. [document1](https://revspace.nl/MHZ19#Command_0x86_.28read_concentration.29) Rev Space by Bertrik Sikken
2. [document2](https://www.analog.com/en/analog-dialogue/articles/complete-gas-sensor-circuit-using-nondispersive-infrared.html): Complete Gas Sensor Circuit Using Nondispersive Infrared (NDIR) by Robert Lee and Walt Kester
3. [document3](https://github.com/UedaTakeyuki/mh-z19/issues/5) A issue report for https://github.com/UedaTakeyuki/mh-z19