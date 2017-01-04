# Welcome to the Smart Alarm wiki!

_smart_alarm_ is an open-source project about building and programming a Internet of Things alarm clock. This repository and wiki provides all information you need to build the smart alarm clock on your own. Cloning the repository files to your Raspberry Pi Zero will enable you to check your soldering and finally run the main program easily. To complete this project you need basic knowledge in soldering and programming. This is what smart_alarm looks from the inside:

<img src="https://lh3.googleusercontent.com/fzJHfbnFJ8ivCRdsbvp2b3iq3OHH7xFXnOOPfsEZTB_wnUl7BGZdeDr1ziNi4YyFPBuGhwT8mKbqcM4=w1854-h990-rw" width="400">

See the following table of content for all information in this wiki:

# [Installation Guide](Installation-Guide)

1. [Raspberry Pi Zero running Raspbian](https://github.com/fgebhart/smart_alarm/wiki/Installation-Guide#1-raspberry-pi-zero-running-raspbian)
2. [Display](https://github.com/fgebhart/smart_alarm/wiki/Installation-Guide#2-display)
3. [Clone Project Code](https://github.com/fgebhart/smart_alarm/wiki/Installation-Guide#3-clone-project-code)
4. [Enable Audio](https://github.com/fgebhart/smart_alarm/wiki/Installation-Guide#4-enable-audio)
5. [Audio Amplifier](https://github.com/fgebhart/smart_alarm/wiki/Installation-Guide#5-audio-amplifier)
6. [Button](https://github.com/fgebhart/smart_alarm/wiki/Installation-Guide#6-button)
7. [Photocell](https://github.com/fgebhart/smart_alarm/wiki/Installation-Guide#7-photocell)
8. [Setup Apache Server](https://github.com/fgebhart/smart_alarm/wiki/Installation-Guide#8-setup-apache-server)
9. [Configure Setup](https://github.com/fgebhart/smart_alarm/wiki/Installation-Guide#9-configure-setup)
10. [WiFi Stick](https://github.com/fgebhart/smart_alarm/wiki/Installation-Guide#10-wifi-stick)
11. [3D-Printed Case](https://github.com/fgebhart/smart_alarm/wiki/Installation-Guide#11-3d-printed-case)
12. [Getting Started](https://github.com/fgebhart/smart_alarm/wiki/Installation-Guide#12-getting-started)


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

## Wiring of the Setup

This image shows the complete wiring of the overall smart_alarm project. Swap the breadboard with the mentioned hole grid board and you will be able to fit everything into the provided 3D-printable case.

<img src="https://github.com/fgebhart/smart_alarm/blob/master/instructions/pics/fritzing_smart_alarm_complete.png" width="700">


## Raspberry Pi Zero GPIO Connections

Consider this image for understanding the connection of the Raspberry PI GPIO connections:

<img src="https://github.com/fgebhart/smart_alarm/blob/master/instructions/pics/zero_gpio_connection.png" width="700">