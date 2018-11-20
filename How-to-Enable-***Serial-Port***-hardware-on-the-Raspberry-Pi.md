## By raspi-config command

### RASPBIAN STRETCH 2018-06-27 Release:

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