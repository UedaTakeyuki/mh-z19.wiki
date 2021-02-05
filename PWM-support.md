PWM is supported at version 3.0.0 and later.

# Basic Idea
According to the [data sheet](https://www.winsen-sensor.com/d/files/MH-Z19B.pdf), the MH_Z19 sensor module periodically provide a CO2 concentration value in the manner they called "PWM" as follows:

1. cycle
The signal is started with a 2 millisecond high-level of Cycle start mark, and following high levels duration which is 500 or fewer times of 2millisecond, then following the low-level signals until 1000 millisecond from the end of Cycle start mark, then following 2millisecond low level. Illustrated as follows:

```
   <---------------------- 1000ms ---------------------------------------------------------------><-->Next cycle
 2ms high-level of Cycle start mark and following N (500 or less) 2ms high-levels                 2ms low-level of Cycle end mark  
_|¯|¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯|_________ __ _|¯| 
 2ms                                                                                              2ms
```

The number of 2ms high-level signal (not include start mark) is in a range of 0 - 500.

2. The number of the 2ms high-level indicate co2 concentration as follows:

```
co2 concentration = N * current setting range /500
```

The range setting can be any of 2000, 5000, 10000.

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

2. To specify gpio and/or range, use --pwm_gpio and/or --pwm_range
```
python -m mh_z19 --pwm --pwm_gpio 12 --pwm_range 2000
{'co2': 220}
```

3. Return timeout error if specified gpio pin can't catch any PWM signal (might have a problem about cabling, or sensor)
```
pi@raspberrypi:~/mh-z19 $ python -m mh_z19 --pwm --pwm_gpio 13
Traceback (most recent call last):
  File "/usr/lib/python2.7/runpy.py", line 174, in _run_module_as_main
    "__main__", fname, loader, pkg_name)
  File "/usr/lib/python2.7/runpy.py", line 72, in _run_code
    exec code in run_globals
  File "/home/pi/mh-z19/mh_z19.py", line 324, in <module>
    print read_from_pwm(gpio=args.pwm_gpio, range=args.pwm_range, )
  File "/home/pi/mh-z19/mh_z19.py", line 212, in read_from_pwm
    raise GPIO_Edge_Timeout("gpio {} edge timeout".format(gpio))
__main__.GPIO_Edge_Timeout: gpio 13 edge timeout
```

# How to use from your application.