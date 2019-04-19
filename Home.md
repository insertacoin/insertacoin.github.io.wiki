Welcome to the insertacoin.github.io wiki!
# Setup

# Installation
## Automatic Installation

## Manual Installation
1. download the INSERTACO.IN VGA OUTPUT overlay file

`
    cd /boot/overlays
    sudo wget https://github.com/insertacoin/iac_overlays/raw/master/bin/iacvga-overlay.dtbo
`

2. download the INSERTACO.IN JOYSTICK Manager application

3. include this code in the end of /boot/config.txt file
`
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
`

# Configuration

# Hardware