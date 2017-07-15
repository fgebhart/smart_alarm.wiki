# 5. Audio Amplifier

This section cares about increasing the volume of the system. Again we don't want to cause oversleeping. So adding an amplifier will solve this problem and give your project enough power to even use it like a small jukebox. We choose to use the Stereo Audio Amplifier PAM8403 Chip (see [datasheet](http://www.diodes.com/_files/datasheets/PAM8403.pdf)) since it is cheap and easy to use.

## 5.1 Connecting the Amplifier

Consider the following fritzing schematic for wiring information:

<img src="https://github.com/fgebhart/smart_alarm/blob/master/instructions/pics/amp_pwm_audio.png" width="500">

As you can see we are using another Raspberry Pi pin for controlling the amplifier. The yellow wire coming from gpio 12 is connected to the amplifiers switch input pin. Therefore we need to add another line of code to all future python scripts (don't worry we've already done this!) which enables the amplifier by just sending a logical one for _turn on_ and a zero for _turn off_ vice versa. This appears to be handy since you might have noticed the noise produced by the Raspberry Pis pulse width modulation.
Once you have connected everything your setup should look similar to the following one:

<img src="https://github.com/fgebhart/smart_alarm/blob/master/instructions/pics/amp_display_system.jpg" width="500">

## 5.2 Testing the Amplifier

Again run one of the following command in order to test the volume of your system:

* `omxplayer ~/smart_alarm/test/example.mp3`
* `python ~/smart_alarm/test/play_sound.py`
* `python ~/smart_alarm/test/say_text.py`

As the sound should be much louder now, you might also want to increase the Raspberry Pis system volume, type:

`amixer set PCM -- 100%`

which sets the system volume to 100%. If you are having trouble playing sounds, you might want to check if your gpio pins alternate functions are still activated. Once you reboot your system the default function will be activated and you will no longer be able to play sounds via pulse-width-modulation on your Pi Zero. Go back to [section 4. Enable Audio](#4-enable-audio). Most likely you just need to reenter the following commands:

`gpio_alt -p 13 -f 0`

`gpio_alt -p 18 -f 5`

which we will include in our `autostart` script later on. Looks like we are done playing sounds. What to do with playing sounds? Stop them!