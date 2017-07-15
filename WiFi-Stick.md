# 10. WiFi-Stick

In order to fit the Raspberry Pi Zero in the 3D-printable case and save a lot of space, we have to take apart the USB-WiFi-Stick and solder it to the Pis underneath test pads. But first make sure to configure your WiFi connection before soldering it to the board. Therefore you might use a USB hub to provide multiple USB connections.

## 10.1 Configure WiFi 

Plug in your WiFi stick and establish a connection to your local network. Once this is done type

`ifconfig`

on your Pis command line to figure out your ip-address. It turns out ssh is no more activated by default since December 2016. To activate ssh type

`sudo raspi-config`

navigate to the `Advanced Options` menu and enable the ssh connection. `sudo reboot` your Pi in order to apply the changes. Now try to connect to your Raspberry Pi using your computer and ssh, like this:

`ssh pi@ip-address`

Replace 'ip-address' in this command by the Pis ip-address or its hostname. Once this connection is established reboot your Pi in order to see if it connects to the configured network automatically. Now shutdown your Pi, unplug all devices and prepare your solder iron.

_***CAUTION:*** After soldering a device to the Raspberry Pi Zeros test pads, you will not be able to plugin other USB devices via the micro USB connection anymore. This includes devices like mouse and keyboard, therefore it is important to be capable of using the ssh connection for all further steps in this instruction. If you prefer playing around with multiple USB devices first, you might just postpone this step to the end of this instruction._

## 10.2 Take Apart WiFi Stick

Like shown on [home of this wiki](https://github.com/fgebhart/smart_alarm/wiki) this project uses the "EDIMAX EW-7811UN Wireless USB Adapter". Of course it should be possible to use just any kind of WiFi USB Stick in this project, but keep in mind that we just tested the one described. 

Now take apart the WiFi-stick by slightly lifting the plastic case at the flat side of the usb plug. You should be able to remove everything, such that you have the bare wifi board laying in front of you, like shown in the picture:

<img src="https://github.com/fgebhart/smart_alarm/blob/master/instructions/pics/wifi_stick_taking_apart.JPG" width="500">

## 10.3 Soldering to Pis Test Pads

After taking apart the WiFi-stick you'll need to cut four wires to a length of about 4cm. Solder the USB connections to the Raspberry Pi Zero test pads like shown in the picture:

<img src="https://github.com/fgebhart/smart_alarm/blob/master/instructions/pics/wifi_stick_connected.JPG" width="500">

Again, keep in mind, that it will not be possible to connect additional USB devices to the Pis micro USB connection after using the USB test pads. Once the soldering is done, plug in the Pis power supply and check if the connection is working. The WiFi-stick should start blinking a few seconds after plugging in the power supply. Wait until booting is done and establish a WiFi ssh connection. All further steps will be based on using a ssh connection like this. In order to check your internet connection and update your Pi to the latest Raspbian version, type:

`sudo apt-get update` and `sudo apt-get upgrade`

## 10.4 Configuring Multiple WiFi Connections (Optional)

If you plan to use your device in multiple networks you'll need to configure them first. By just using one WiFi connection you might just skip this step. Adding additional network connections you need to modify the file `/etc/wpa_supplicant/wpa_supplicant.conf`. Therefore type:

`sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`

and add additional network connections like this:

<img src="https://github.com/fgebhart/smart_alarm/blob/master/instructions/pics/multiple_networks.jpg" width="500">

for more information check [this tutorial](http://www.algissalys.com/how-to/how-to-raspberry-pi-multiple-wifi-setup-through-the-command-line).
