# Welcome to the Smart Alarm wiki!

_Smala_ is an open-source project about building and programming a _Smart Internet of Things alarm clock_. This [repository](https://github.com/fgebhart/smart_alarm) and [wiki](https://github.com/fgebhart/smart_alarm/wiki) provides all information you need to build the smart alarm clock on your own. After soldering the hardware parts, 3d-printing the case, assembling and cloning the code to your Raspberry Pi you will be able to configure your system as you like! To complete this project you might need basic knowledge in soldering and programming. This is what smart_alarm looks from the inside:

<img src="http://i.imgur.com/v1F8rrX.jpg" width="400">

See the table of content for our wiki in the sidebar on the right!

## Hardware Needed

In order to complete the project you need the following (or similar) things:

* **Raspberry Pi Zero** (with minor changes you might as well use a different Raspberry Pi)
* Keyboard, Mouse and Screen (for initial setup)
* **Micro SD Card** (8GB or more is recommended)
* **USB-WiFi-Stick** (for example: EDIMAX EW-7811UN Wireless USB Adapter)
* **Audio Amplifier** (PAM8403)
* **Hole Grid Board** (70mm x 50mm x 1.2mm, 24x18 holes, plus one hole in each corner, can be found easily online)
* **Button** (Tactile Switch)
* **Photocell** (Photoresistor)
* **Speaker** (3 Watt 4 Ohm 40mm diameter)
* **14-Segment Alphanumeric Display**
* **Screws**: 4x M2 6mm, 4x M2.5 6mm, 4x M2.5 16mm
* Resistors, Capacitors, Wires, ...

## Wiring

This image shows the complete wiring of the overall smart_alarm project. Swap the breadboard with the mentioned hole grid board and you will be able to fit everything into the provided 3D-printable case. Note that I couldn't find the appropriate LEDs in Fritzing so I just used those with four legs. Check the [LEDs section]() for more information.

<img src="http://i.imgur.com/2OH4YiW.png" width="700">

## Raspberry Pi Zero GPIO Connections

Consider this image for a better understanding of the connection of the Raspberry PI GPIO connections:

<img src="http://i.imgur.com/jC4yKy8.png" width="700">

## CAD Design

The 3D-printable design can be [downloaded on thingiverse](https://www.thingiverse.com/thing:2009740) and will be described in [section 11. 3D Printed Case](https://github.com/fgebhart/smart_alarm/wiki/11.-3D-Printed-Case):

<img src="http://i.imgur.com/ZMnoVmL.jpg" width="400">


***

**-> jump right in with the first step:** [1. Set up Raspberry Pi Zero](https://github.com/fgebhart/smart_alarm/wiki/1.-Set-up-Raspberry-Pi-Zero)