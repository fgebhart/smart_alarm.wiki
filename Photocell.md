# 7. Photocell

Ok, I think we organized the _wake-up-process_ quite well, let's now care about the sleeping process. You might have noticed a little hole in the front face of the case. This hole is supposed to hold the photocell (photoresistor). Of course this step is optional, but once you use your alarm clock during night and day, you might recognize the unsuitable brightness of the display. Sure we are able to change the brightness of the display via coding, but wouldn't it be awesome to have the display controlled automatically? This is where the photocell comes into play. It is capable of recognizing the surrounding brightness in your room. Reading the sensors data we are able to calculate the desired display brightness. Now let's see how to connect the photocell to our setup:


## 7.1 Connecting the Photocell

Consider the following fritzing schematic for connecting the photocell to your setup. Note that this graphic is the complete and final wiring of the overall smart alarm project.

<img src="https://github.com/fgebhart/smart_alarm/blob/master/instructions/pics/fritzing_smart_alarm_complete.png" width="500">

Since both photocell and button do not consume much power at all, connecting both to the same power supply pin and ground pin of the Raspberry Pi Zero is possible. You can do this by connecting the photocell wires to the soldering joint at the button on the lower edge of the hole grid board. Your connections should look similar to this one:

<img src="https://github.com/fgebhart/smart_alarm/blob/master/instructions/pics/photocell_soldering.JPG" width="300">

Make sure to use wires with a length of about 15cm in order to install the photocell in the top of the case. If the photocell doesn't fit into the provided hole you might use a sharp knife to slightly enlarge the holes. Take a pen (or some other thin tool) and press the photocell into the flat laying case. The wires can be arranged through the provided slit in the wall between top and body of the case. In the end your installation and wiring should look similar to the following picture:

<img src="https://github.com/fgebhart/smart_alarm/blob/master/instructions/pics/photocell_in_case.JPG" width="500">


## 7.2 Testing the Photocell

Once you are satisfied with the connection of your photocell you might want to check it. Therefore navigate to the `/tests` folder and run the following python script, by typing:

`cd ~/smart_alarm/tests/`

`python reading_brightness.py`

If you have done everything flawlessly this script should print you your surrounding brightness. Cover the sensor with your fingers and check the data output in your command line.