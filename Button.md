# 6. Button

How to stop sounds? - Sure by pushing buttons! Once you woke up you need to stop the alarm. Therefore we need to add a button to our project.

## 6.1 Connecting the Button

All of you who have been working with buttons already might know about bouncing and debouncing. If you do not know about it, you might want to read [this excellent tutorial by Raspi.TV](http://raspi.tv/2014/rpi-gpio-update-and-detecting-both-rising-and-falling-edges). If you don't want to read too much, skip the tutorials, grab your button and start wiring. Consider the following fritzing for the wiring:

<img src="https://github.com/fgebhart/smart_alarm/blob/master/instructions/pics/button_debounce_zero.jpg" width="500">

You might choose some space at the bottom of your hole grid board to solder the connections to. Make sure not to get too close to the speaker. You need two resistors: 1x 1k Ohm and 1x 10k Ohm, one capacitor with 100nF and some wires. Connect everything like shown in the image above. The 1k Ohm resistor is connected between the two red wires, the 10k Ohm resistor is connected between the yellow and black wires. Your soldering on the hole grid board should look like the following picture. On the front:

<img src="https://github.com/fgebhart/smart_alarm/blob/master/instructions/pics/button_debounce_front.JPG" width="500">

And on the back:

<img src="https://github.com/fgebhart/smart_alarm/blob/master/instructions/pics/button_debounce_back.JPG" width="500">

If you got your case already printed you might want to check if the button fits into the provided slot like this:

<img src="https://github.com/fgebhart/smart_alarm/blob/master/instructions/pics/button_in_case.JPG" width="500">


## 6.2 Testing the Button

Like in the previous steps we are going to use a python testing script provided in our [project repository](https://github.com/fgebhart/smart_alarm). If your button is connected like described above and you already did [clone our project repository](#3-clone-project-code) run the provided python script:

`python smart_alarm/tests/button_input.py`

you should see the line `button is: 0` printed to your terminal many times. Once you press your button the line changes to `button is: 1`. If this works, your soldering is correct! If not, check the fritzing diagram from above and recap the [mentioned tutorial](http://raspi.tv/2014/rpi-gpio-update-and-detecting-both-rising-and-falling-edges).