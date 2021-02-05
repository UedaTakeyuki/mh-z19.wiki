version 3.0.0 and later supports PWM.

# Cabling
Connect with 3 wires as follows:

|  RPi  |  MH_Z19  |
| ---- | ---- |
|  5V  |  Vin  |
|  GND  |  GND  |
| Any gpio, 12(BCM) is recommended)| PWM|

# How to use as command.
1. with --pwm, using default gpio(12 by BCM) and range(5000)
```bash:
pi@raspberrypi:~/mh-z19 $ python -m mh_z19 --pwm
{'co2': 540}
```


# How to use from your application.