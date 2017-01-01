--------------------IMAGE OF FINAL SMART ALARM IN CASE---------------------------

# Welcome to the Smart Alarm wiki!

_smart_alarm_ is an open-source project about building and programming a Internet of Things alarm clock. This repository and wiki provides all information you need to build the smart alarm clock on your own. Cloning the repository files to your Raspberry Pi Zero will easily enable you to check your soldering and finally run the main program. To complete this project you need basic knowledge in soldering and programming. The current features of the project are:

* ...
* ...

This wiki provides an instruction of how to set up the smart alarm project. It includes soldering, 3d printing and setting up the software.


See the following table of content for all information in this wiki:

# [Installation Guide](Installation-Guide)

1. Raspberry Pi Zero running Raspbian
2. WiFi-Stick
3. Display
4. Enable Audio
5. Audio Amplifier and Speaker
6. Button
7. Photocell
8. Clone Project Code
9. Configure something
10. 3D-Printed Case


## Hardware Needed

In order to complete the project you need the following (or similar) things:

* **Raspberry Pi Zero** (with minor changes you might as well use a different Raspberry Pi)
* Keyboard, Mouse and Screen (for initial setup)
* **Micro SD Card** (8GB or more is recommended)
* **USB-WiFi-Stick** (for example: EDIMAX EW-7811UN Wireless USB Adapter)
* **Audio Amplifier** (PAM8403)
* **Hole Grid Board** (70mm x 50mm x 1.2mm, 24x18 holes, plus one hole in each corner, can be found easily online)
* **Speaker** (3 Watt 4 Ohm 40mm diameter)
* **14-Segment Alphanumeric Display**
* **Screws**: 4x M2 6mm, 4x M2.5 6mm, 4x M2.5 16mm
* Resistors, Capacitors, Wires, ...

## Wiring of the Setup

This image shows the complete wiring of the overall smart_alarm project. Swap the breadboard with the mentioned hole grid board and you will be able to fit everything into the provided 3D-printable case.

<img src="https://github.com/fgebhart/smart_alarm/blob/master/instructions/pics/fritzing_smart_alarm_complete.png" width="700">


## Raspberry Pi Zero GPIO Connections

Consider this image for understanding the connection of the Raspberry PI GPIO connections:

<img src="https://github.com/fgebhart/smart_alarm/blob/master/instructions/pics/zero_gpio_connection.png" width="700">