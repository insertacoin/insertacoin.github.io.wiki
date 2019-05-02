**DEFAULT ROOT LOGIN PASSWORD: linux**

# Installation Script
``` bash
wget http://insertaco.in/iac-rpi-batocera.sh
sudo chmod a+x iac-rpi-batocera.sh
sudo iac-rpi-batocera.sh
```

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
mkdir ~/iacgamepad
wget -P ~/iacgamepad/ https://github.com/insertacoin/iac_joystick/raw/master/bin/iacgamepad
chmod a+x ~/iacgamepad/iacgamepad
echo "~/iacgamepad/iacgamepad &" >> /userdata/system/custom.sh
```