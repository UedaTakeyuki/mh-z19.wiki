# Problems

# Steps
## 1. Check the link source of **/dev/serial0**
The device file for uart which mh_z19 is connected is a symbolic link. You can check the link source by ``` ls -la /dev/serial0 ``` as follow:

```bash:
pi@raspberrypi:~/mh-z19 $ ls -la /dev/serial0
lrwxrwxrwx 1 root root 7 May 16 20:24 /dev/serial0 -> ttyAMA0
```

In the above example, the link source is **/dev/ttyAMA0**