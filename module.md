# Install

pip install mh_z19

# Import

import mh_z19

# Functions

## read(<small>[serial_console_untouched=False](https://github.com/UedaTakeyuki/mh-z19/wiki/module#serial_console_untouched)</small>):
Read CO2 concentration and return as following json string:
{'co2': 583}
- [source code](https://github.com/UedaTakeyuki/mh-z19/blob/master/pypi/mh_z19/__init__.py#L82)

## def read_all(serial_console_untouched=False):

# Untested functions
I'm afraid following functions are not tested due to lack of necessary devices and apparatus for test.
I'll really appreciate if some kindly person who has necessary stuffs try following functions and tell me the result as a [issue report](https://github.com/UedaTakeyuki/mh-z19/issues), thank you!

## abc_on()
The command 0x79 **ON/OFF Auto Calibration** on the Software Section on the [DataSheet](https://www.winsen-sensor.com/d/files/MH-Z19B.pdf).
This function set ABC as **ON**.

## abc_off()
The command 0x79 **ON/OFF Auto Calibration** on the Software Section on the [DataSheet](https://www.winsen-sensor.com/d/files/MH-Z19B.pdf).
This function set ABC as **OFF**.

## span_point_calibration(span)
The command 0x88 **Calibrate Span Point (SPAN)** on the Software Section on the [DataSheet](https://www.winsen-sensor.com/d/files/MH-Z19B.pdf).

## xero_point_calibration()
The command 0x87 **Calibrate Span Point (ZERO)** on the Software Section on the [DataSheet](https://www.winsen-sensor.com/d/files/MH-Z19B.pdf).

## detection_range_5000()
The command 0x99 **Detection range setting** on the Software Section on the [DataSheet](https://www.winsen-sensor.com/d/files/MH-Z19B.pdf).
This function set range as 5000.

## detection_range_2000()
The command 0x99 **Detection range setting** on the Software Section on the [DataSheet](https://www.winsen-sensor.com/d/files/MH-Z19B.pdf).
This function set range as 2000.

## checksum(array)
Compute the ***Checksum*** for the array of int value and return as packed value for ***unsigned char***

# serial_console_untouched
In default, the default serial port on the Raspberry Pi is occupied by the **serial console** for debugging. To send commands to sensor module via serial port, need to rent **serial port** from the serial console as **stop** serial console temporary during send command and read a response, then **reopen** serial console.  

If you are using the serial port, or you've stopped the serial console by yourself, the temporal stopping of the serial console is meaningless or harmful in some cases. In these case, set this param as ``true``.

