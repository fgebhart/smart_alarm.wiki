# 12. Getting Started

Congratulations! You're done building your own smart_alarm IoT alam clock. Plug in your power supply and watch your alarm clock booting up. The `autostart.sh` script should be started automatically on each boot. Therefore the apache2 server and the `smart_alarm.py` script should be started as well. Now you are able to set your alarm via your mobile phone, laptop or any other computer connected to your home wifi. Open your browser and type:

`http://ip-address-of-your-pi`

Once you completed step [9.2 Change Hostname](https://github.com/fgebhart/smart_alarm/wiki/Installation-Guide#92-change-hostname) you are as well able to simply type:

`your-pis-hostname`

in your browser. If your browser now starts your search-engine to search the web for your pis hostname you need to `http://` in front of the hostname. If your apache server is set up and configured to point to the `python_server.py` script you should be able to see the graphical user interface of the smart alarm project. Start playing around a little to get familiar with all the options and possibilities.

_**Note**: On smartphones you are able to create shortcuts pointing to the desired webpage for your home screen. It appears like a separate APP and might be handy for an easier configuration of your smart alarm._

Make sure to add some of your favorite wake-up-music to your Raspberry Pi at `/home/pi/smart_alarm/music/` as well as adding your favorite radio station to the music player clients playlist, like described in step [4.5 Install Music Player Client & Daemon](https://github.com/fgebhart/smart_alarm/wiki/Installation-Guide#45-install-music-player-client--daemon).

Finally you got everything set up! Feel free to adapt the coding and the hardware to your needs. We already had tons of ideas which features we also could add to the project. In order to leave space for _your_ improvements we decided not to add too many features. But if you are looking for some inspiration check the following list of possible future features:

* Speech Recognition
* Wake with light (add ultra bright LED)
* Add battery for mobile usage
* Usage as Jukebox (add stereo, increase max volume)
* ...

We hope you like our project and have fun building and coding it! We appreciate any kind of support. Let us know it you want to participate in this project and contribute to our repository.