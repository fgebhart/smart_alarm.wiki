# 3. Clone Project Code

In order to test the hardware we are using in the following steps it might be handy to clone the project code of the [smart_alarm github repository](https://github.com/fgebhart/smart_alarm) to your Raspberry Pi first. Make sure you are in the terminal of your Raspberry Pi, whether by using ssh or by simply connecting a screen and keyboard. Establish an internet connection and make sure you are in your home folder by typing `cd`. Run the following command to install git:

`sudo apt-get install git`

Next type:

`git clone https://github.com/fgebhart/smart_alarm.git`

to clone the repository files to your Pi. This might take some minutes. Once everything is downloaded to your Pi go to the folder `/home/pi/smart_alarm/tests/` by typing:

`cd /home/pi/smart_alarm/tests/`

and run the following python script in order to display the time on your alphanumeric display:

`python display_time.py`

Also you might want to run

`python scroll_text.py`

and play around a little with the given python script.
If you should encounter problems using the [adafruit Python LED Backpack library](https://github.com/adafruit/Adafruit_Python_LED_Backpack) try to recap the instructions in [section 2. Display](#2-display) and follow the steps in the mentioned [adafruit 14-Segment Alpha-numeric LED FeatherWing tutorial](https://learn.adafruit.com/14-segment-alpha-numeric-led-featherwing/overview) to check if you did not forget anything.