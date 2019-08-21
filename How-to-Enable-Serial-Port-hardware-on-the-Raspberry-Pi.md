## By raspi-config command
The screen interface of Raspi-config command depend on it release version.

### RASPBIAN STRETCH 2018-06-27 Release:
![](https://github.com/UedaTakeyuki/mh-z19/blob/master/pic/ss.2018-11-20.10.49.14.png?raw=true)
![](https://github.com/UedaTakeyuki/mh-z19/blob/master/pic/ss.2018-11-20.10.49.28.png?raw=true)
![](https://github.com/UedaTakeyuki/mh-z19/blob/master/pic/ss.2018-11-20.10.49.40.png?raw=true)
![](https://github.com/UedaTakeyuki/mh-z19/blob/master/pic/ss.2018-11-20.10.49.50.png?raw=true)
![](https://github.com/UedaTakeyuki/mh-z19/blob/master/pic/ss.2018-11-20.10.49.59.png?raw=true)
![](https://github.com/UedaTakeyuki/mh-z19/blob/master/pic/ss.2018-11-20.10.50.06.png?raw=true)
![](https://github.com/UedaTakeyuki/mh-z19/blob/master/pic/ss.2018-11-20.10.50.22.png?raw=true)
## By editing /boot/config.txt file

Add the line ***enable_uart=1*** to the end of /boot/config.txt file as follows:

```bash:

# Uncomment this to enable the lirc-rpi module
#dtoverlay=lirc-rpi

# Additional overlays and parameters are documented /boot/overlays/README

# Enable audio (loads snd_bcm2835)
dtparam=audio=on

# ↓↓↓↓↓ Add this line ↓↓↓↓↓
enable_uart=1
``` 

Then, reboot to enable this setting as follows:

```bash:
sudo reboot
```

Following shell script add the line to end of /boot/config.txt file and ask "Would you like to reboot now?".
Actually, this is bottom half of [setup.sh](https://github.com/UedaTakeyuki/mh-z19/blob/master/setup.sh) script.

```bash:
sudo sed -i "s/^enable_uart=.*/enable_uart=1/" /boot/config.txt
read -p "Would you like to reboot now?  (y/n) :" YN
if [ "${YN}" = "y" ]; then
  sudo reboot
else
  exit 1;
fi
```

## The side effect difference.
As reported [issue #13](https://github.com/UedaTakeyuki/mh-z19/issues/13) by [joshuajon](https://github.com/joshuajon), above 2 methods have a different side effect for permissions of opened serial ports as follows:

- **By raspi-config command**: The serial ports are opened with permission ```crw-rw-rw- 1 root dialout``` 
- **By editing /boot/config.txt file**: The serial ports are opened with permission ```crw--w---- 1 root tty```

So, if you would use it without **root** permission, the former might be comfortable.
