# 2. Display

This step contains the soldering and configuration of the "Alphanumeric Display". Again you might choose a different display. Doing so you have to apply small changes when it comes to coding as well as using the 3d-printable case. The display, we are using for this project, goes by the name "Adafruit 0.54" Quad Alphanumeric FeatherWing Display" and is [provided by adafruit](https://www.adafruit.com/products/3127). This model comes together with the 14-Segment Alphanumeric LED FeatherWing containing the HT16K33 driver chip, which handles the multiplexing of the commands. Therefore we are able to control the display using the Raspberry Pi and I²C protocol. And of course [adafruit also provide a ready-to-use library](https://github.com/adafruit/Adafruit_LED_Backpack), which enables us of simply sending all kinds of strings to the display. But first lets care about the soldering.

## 2.1 Display Assembly

Follow [this nice instructions given by adafruit](https://learn.adafruit.com/14-segment-alpha-numeric-led-featherwing/) for information about the assembly of the display and the FeatherWing. First you need to solder some pins to the FeatherWing:

<img src="https://github.com/fgebhart/smart_alarm/blob/master/instructions/pics/feather_pins_solder.JPG" width="500">

Next you need to plug the display into the FeatherWing board and solder all the pins to the board. Again check the [adafruit tutorial](https://learn.adafruit.com/14-segment-alpha-numeric-led-featherwing/) for details and orientation of the displays assembly.

<img src="https://github.com/fgebhart/smart_alarm/blob/master/instructions/pics/display_pins_solder.JPG" width="500">

In order to check the display you need to connect it to the Raspberry Pi. Therefore you might want to grab some wires, preferably multiple colors. But before connecting everything together, we recommend to first take the hole grid board and cut out a hole in the lower center. The hole grid board which we are using is 70mm times 50mm and fits perfectly into the provided case. Use the cordless mill to cut a hole into the board, like shown in this picture:

<img src="https://github.com/fgebhart/smart_alarm/blob/master/instructions/pics/drill_board_hole.JPG" width="500">

If you already have printed the case you might take the chance to see if it fits. Put the speaker on the provided cut-out and the hole grid board on top of it. Since those boards are not the highest quality, the position of the four holes at the edges of the board may vary a bit. Don't worry if two of the holes are not fitting exactly to the corresponding screw holes, everything will be squeezed together in the end, such that the use of two screws will be perfectly fine.

<img src="https://github.com/fgebhart/smart_alarm/blob/master/instructions/pics/grib_board_in_case.JPG" width="500">

Once you are done preparing the hole grid board, soldering the display to the Pi is up next. Grab your colored wires and cut them to a length of about 10cm. Put the display centered into the top row of holes. Check the [adafruit tutorials pinout page](https://learn.adafruit.com/14-segment-alpha-numeric-led-featherwing/pinouts) for details about the wiring. You need to connect four wires: 3.3V; GND and the two I²C pins: SDA and SCL. Consider the following schematic diagram concerning the wiring of the display and the Raspberry Pi:

<img src="https://github.com/fgebhart/smart_alarm/blob/master/instructions/pics/fritzing_display_zero.jpg" width="500">

Having the display and the raspberry pi successfully soldered and mounted on the hole grid board, your setup should look something like this:

<img src="https://github.com/fgebhart/smart_alarm/blob/master/instructions/pics/display_zero_board.JPG" width="500">

Now continue installing the corresponding Adafruit library.


## 2.2 Install Display Library

Once you are done assembling you need to install the [Adafruit_LED_Backpack library](https://github.com/adafruit/Adafruit_LED_Backpack). First prepare your system by typing:

`sudo apt-get update`

`sudo apt-get install build-essential python-dev`

also you'll need to install the python-smbus and python-imaging libraries:

`sudo apt-get install python-smbus python-imaging`

In your Raspberry Pis home folder type:

`git clone https://github.com/adafruit/Adafruit_Python_LED_Backpack.git`

in order to clone the Adafruit github repository to your Pi. Unzip the file, navigate inside the library's directory and execute the setup.py file:

`sudo python setup.py install`


## 2.3 Testing the Display

Once your installation is finished and your assembly is faultlessly you might go ahead and check if the display is working. First enable the I²C protocol by typing:

`sudo raspi-config`

navigate to the `Advanced Options` menu and enable the I²C protocol. `sudo reboot` your Pi to apply the changes. Now switch to the folder

`cd /Adafruit_Python_LED_Backpack/examples/`

and run the following test script:

`python alphanum4_test.py`

If you have done everything right, you should be able to see a text message running through the display. Having trouble lighting up all segments you might want to check all your soldering joints again.