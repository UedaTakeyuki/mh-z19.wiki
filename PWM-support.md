PWM is supported at version 3.0.0 and later.

# Basic Idea
According to the [data sheet](https://www.winsen-sensor.com/d/files/MH-Z19B.pdf), the MH_Z19 sensor module periodically provide a CO2 concentration value in the manner they called "PWM" as follows:

```
   <---------------------- 1000ms --------------------------------------------------------------->  
 2ms high-level of Cycle start mark and following N (500 or less) 2ms high-levels                 2ms low-level of Cycle end mark  
_|¯|¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯|_________ __  
 2ms                                                                                              2ms
```

# Cabling
Connect with 3 wires as follows:

|  RPi  |  MH_Z19  |
| ---- | ---- |
|  5V  |  Vin  |
|  GND  |  GND  |
| Any gpio, 12(BCM) is recommended)| PWM|

# Basic Idea


# How to use as command.
1. with --pwm, using default gpio(12 by BCM) and range(5000)
```bash:
pi@raspberrypi:~/mh-z19 $ python -m mh_z19 --pwm
{'co2': 540}
```

2. To specify gpio and/or range, use --pwm_gpio and/or --pwm_range
```
python -m mh_z19 --pwm --pwm_gpio 12 --pwm_range 2000
{'co2': 220}
```

# How to use from your application.