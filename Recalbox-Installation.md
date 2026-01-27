**DEFAULT ROOT LOGIN PASSWORD: recalboxroot**

# Installation Script
``` bash
wget https://raw.githubusercontent.com/insertacoin/insertacoin.github.io/refs/heads/master/iac-rpi-recalbox.sh
chmod a+x iac-rpi-recalbox.sh
./iac-rpi-recalbox.sh
```
> Even with this script you will need to manually enable the Audio and VGA output.

# Manual Installation
1. Remount partitions to write
``` bash
mount -o remount, rw /boot
mount -o remount, rw /
```
2. Download IAC VGA Output overlay
``` bash
wget -P /boot/overlays/ https://github.com/insertacoin/iac_overlays/raw/master/bin/iacvga-overlay.dtbo
```
3. Download IAC Gamepad service
``` bash
wget -P /usr/lib/ https://github.com/insertacoin/iac_joystick/raw/master/bin/libwiringPi.so
wget -P /bin/ https://github.com/insertacoin/iac_joystick/raw/master/bin/iacgamepad
chmod a+x /bin/iacgamepad
wget -P /etc/init.d/ https://github.com/insertacoin/iac_joystick/raw/master/service/S99iacgamepad.sh
chmod a+x /etc/init.d/S99iacgamepad.sh
```
4. Include /boot/config.txt IAC settings
``` bash
## INSERT A COIN
# Disable IIC and SPI to use VGA output
dtparam=i2c_arm=off
dtparam=spi=off
 
# Enable audio output
dtparam=audio=on
disable_audio_dither=1
audio_pwm_mode=2
dtoverlay=pwm-2chan,pin=18,func=2,pin2=19,func2=2
hdmi_force_hotplug=1
 
# Enable the VGA output
#dtoverlay=iacvga-overlay
#enable_dpi_lcd=1
#dpi_output_format=6
#display_default_lcd=1
#dpi_group=2            # set screen resolution to 800x600
#dpi_mode=9
 
# Disable false warning by power supply noise issue
# solved in revision 2
avoid_warnings=2
```
5. Restart
``` bash
reboot -f
```

# Configure IAC Gamepad
todo: create screenshots.
1. inside the Recalbox interface press the START button to open the MAIN MENU

# Enable IAC Audio Output
todo: create screenshots.
1. inside the Recalbox interface press the START button to open the MAIN MENU
2. go to SOUND SETTINGS
3. change OUTPUT DEVICE to JACK

# Enable VGA Output
1. as root user open the /boot/config.txt
``` bash
mount -o remount, rw /boot
nano /boot/config.txt
```
2. search the "Enable VGA output" and uncomment the lines below
``` bash
dtoverlay=iacvga-overlay
enable_dpi_lcd=1
dpi_output_format=6
display_default_lcd=1
dpi_group=2            # set screen resolution to 800x600
dpi_mode=9
```