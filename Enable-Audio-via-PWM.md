# 4. Enable Audio via PWM

## 4.1 Low-Pass-Filter Circuit

You might have noticed the Raspberry Pi Zeros lack of an audio output. Building an alarm clock without any chance of playing sounds might cause a bunch of oversleeps and angry bosses. But don't worry some skillful people already found a hack to cover the lacking audio output. All you need to do is following the [adafruit tutorial of how to Add a Basic Audio Output to Raspberry Pi Zero](https://learn.adafruit.com/adding-basic-audio-ouput-to-raspberry-pi-zero/overview). Stick to [Option 2. Manually Assigning PWM pins](https://learn.adafruit.com/adding-basic-audio-ouput-to-raspberry-pi-zero/pi-zero-pwm-audio#option-2-manually-assigning-pwm-pins) for and detailed instruction of how to configure your Raspberry Pi Zero. Here is a short summary of what you need to do. First update your Pi to the latest version:

`sudo apt-get update`

Then install the GPIO library:

`sudo apt-get install raspi-gpio`

Clone the [WiringPi repository](https://git.drogon.net/?p=wiringPi;a=summary) to your Pi and install it [like described in this tutorial](http://wiringpi.com/download-and-install/) by typing:

`git clone git://git.drogon.net/wiringPi`

Once it is successfully downloaded, change directory and build the files:

`cd ~/wiringPi`

`./build`

Run:

`gpio -v` and `gpio readall`

to check if your installation was successful. Like displayed in the `readall` output you see the function of all pins of your Raspberry Pi Zero:

<img src="https://github.com/fgebhart/smart_alarm/blob/master/instructions/pics/gpio_functions.jpg" width="500">

Change directory to:

`cd ~/smart_alarm/tests/`

Now compile and install the file `gpio_alt.c` by typing:

`gcc -o gpio_alt gpio_alt.c`

`sudo chown root:root gpio_alt`

`sudo chmod u+s gpio_alt`

`sudo mv gpio_alt /usr/local/bin/`

Finally we are able to change the alternate functions of the Pis gpio pins. Like mentioned before we are looking to change the functions of pin 13 and 18 in order to enable PWM. Therefore you need to type:

`gpio_alt -p 13 -f 0`

`gpio_alt -p 18 -f 5`

Keep in mind, that once you are rebooting your Pi, these functions will be reset to their default function. But don't worry we will cover this concern later by providing a script which is being executed every time on bootup.
If you now run the command `gpio readall` again, you will notice the new and desired functions of the pins 13 and 18.

Using the alternate function of pins 13 and 18 enables the usage of _pulse-width-modulation_. Together with a small _low-pass-filter_ circuit we are able to generate a basic audio output. Consider the following schematic diagram for the wiring of the circuit.

<img src="https://github.com/fgebhart/smart_alarm/blob/master/instructions/pics/fritzing_pwm_audio_zero.jpg" width="500">

You'll need some resistors and capacitors to build the mentioned low-pass-filter. Of course you might just start soldering the circuit to your hole grid board, but we recommend to first use a breadboard to make sure you connect everything right and test the filter. Note that there are two low-pass-filter, each for one audio output, namely _right_ and _left_. There is only a need to have one audio output for this project, since there is just one speaker. On the next couple of pictures you will recognize two low-pass-filters, though. This is just because we had some earlier plans of adding two speakers. So don't worry about it and choose what you need for your project. If you are going to build the alarm clock with just one speaker, one filter (=one audio output) is enough.
The resistors you need for the low-pass-filter are 150 Ohm and 270 Ohm. The capacitors need to have 10nF and 1µF. Try to find some space on your hole grid board where the resistors and capacitors don't contact the speaker, like shown in the next picture:

<img src="https://github.com/fgebhart/smart_alarm/blob/master/instructions/pics/pwm_audio_front.JPG" width="500">

Solder the wires following the fritzing connection diagram above. Once you are done, your circuit should look something like the next picture. The green wires at the bottom are the one coming from Raspberry Pi Zero pins 13 and 18, the black wires at the top of the image are ground and coming from Pi as well. The green wires at the edge of the board are the audio output coming from the low-pass-filter and will be connected to the speaker and later on to the amplifier in order to increase the volume.

<img src="https://github.com/fgebhart/smart_alarm/blob/master/instructions/pics/pwm_audio_back.JPG" width="500">

Again note, that there is no need for both low-pass-filter, controlling just one speaker requires only one filter.

## 4.2 Testing Sound

Once your circuit is soldered and your alternate pin function is configured via device tree overlay, like described in [this tutorial](https://learn.adafruit.com/adding-basic-audio-ouput-to-raspberry-pi-zero/pi-zero-pwm-audio) you are ready to test your Raspberry Pi Zeros capability of playing sound. Therefore it might be handy to install the omxplayer, by typing: (note: if you did install the Raspbian OS rather than the Lite version, omxplayer is already installed by default)

`sudo apt-get install omxplayer`

now change folder and run omxplayer to play the example audio file:

`cd ~/smart_alarm/tests/`

`omxplayer example.mp3`


## 4.3 Install pygame

You also need to install the pygame python library in order to play audio files via your python script. Doing so you need to:

`sudo apt-get install python-pygame`

Once this is done you should be able to run the following command:

`python smart_alarm/tests/play_sound.py`

The `play_sound.py` script reads the file in `/home/pi/smart_alarm/smart_alarm/music/Festival.mp3` and uses pygame library to play the `.mp3` file.


## 4.4 Install Python Text to Speech

As well as `.mp3` files we want to get the alarm clock speaking. Therefore we need to install the [python text to speech package (pyttsx)](https://pypi.python.org/pypi/pyttsx). But first we have to install pip:

`sudo apt-get install python-pip`

Now install pyttsx and the necessary python-espeak library:

`sudo pip install pyttsx`

`sudo apt-get install python-espeak`

Again test your system by running:

`python smart_alarm/tests/say_text.py`

This script prompts you to enter a text and reads it by using pyttsx and espeak.


## 4.5 Install Music Player Client & Daemon

Because we don't just want to play mp3 files which we have locally on the Pis sd card, we need to install the [Music Player Client & Daemon](https://musicpd.org/). Using the music player client (mpc) we are able to listen to tons of different internet radio stations. Since this alarm clock is a _Internet of Things_ alarm clock, we for sure want to enable listening to internet radio stations. So go ahead and install

`sudo apt-get install mpd mpc`

Now you can use your own client to play the internet radio station you like. Check the most important commands:

* `mpc add radio_station_name` : Adds your station to the mpc playlist
* `mpc playlist` : Displays the content of the mpc playlist
* `mpc clear` : Clears the current playlist
* `mpc play` : plays your playlist, with one radio station at random
* `mpc stop` : stops the play of some station

In the end we are using those commands via our python scripts together with the python library `os` like this:

`os.system('mpc play')`

But before we are able to run your playlist of radio stations, we first need to add at least one station. Of course there are millions of stations out there and you will find the one you like, but I know you don't want to start searching the web, so I suggest using one of the following two:

* http://streaming.radionomy.com/The-Smooth-Lounge?lang=en-US%2cen%3bq%3d0.8%2cde%3bq%3d0.6
* http://orange-01.live.sil.at:8000 

Depending on your system or where you live you might have to listen to commercials each time you start those stations. So back to our system.
Enter the following command to your Raspberry Pi Zeros command line to add the mentioned internet radio station:

`mpc add http://orange-01.live.sil.at:8000`

Now start and stop your playlist in order to check if the music player client is working.
