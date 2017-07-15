# 1. Raspberry Pi Zero running Raspbian

In order to complete this project you need to set up a Raspberry Pi running Raspbian (Lite), the Debian version of Raspberry Pi. Sure you might use different Raspberry Pis and a different OS, but therefore you might need to modify your system somehow. For example if you want to use Raspberry Pi 3 you don't have to buy and use an additional WiFi-stick, might just use the on-board audio output, but might not be able to use the provided 3D-printable case. So by changing some parts of this project you got to keep in mind that this instruction is based on using Raspberry Pi Zero.

## 1.1 Installing Raspbian

First visit the [Raspberry Pi downloads page](https://www.raspberrypi.org/downloads/raspbian/) and download the latest Raspbian Lite image. We decided to work with the Lite version, since this project has no need for a graphical user interface. Now follow the [instructions page](https://www.raspberrypi.org/documentation/installation/installing-images/README.md) of how to download and write the Raspbian image to your sd-card. Once your sd-card is set up, plug it into your Pi and connect mouse, keyboard and screen to the Pi.

## 1.2 Enabling SSH (Optional)

If you want to control your Pi via remote, navigate to the config menu of the Pi and enable ssh:

`sudo raspi-config`

select the `Advanced Options` menu and press enter. Now select the option `SSH` and press enable. After `sudo reboot`ing your Pi the changes are applied. By typing:

`ifconfig`

the Raspberry Pi will tell you its ip-address. From your computer now, being in the same network, you are able to connect to the Pi via ssh like:

`ssh pi@ip-address`

enter the password and login to your Pi.