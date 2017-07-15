# 9. Configure Setup

In this section we will explain you the final configurations you have to perform in order to get the system working. This includes system configurations, linking the _autostart.sh_ script to the boot process, changing the Pis hostname in order to provide an easy user access and change your Pis user password for more safety.

## 9. 1 Autostart Script & Environment Variable
We need the path to the folder containing the python scripts in some places. Therefore we have to define the environment variable “smart_alarm_path”. The standard way is defining the variable in /etc/environment. To do this just add the following line at the end of the file:

`smart_alarm_path=”/path/to/smart_alarm/smart_alarm”`

The default path would be “/home/pi/smart_alarm/smart_alarm”

Besides the apache web server, which should always be running, the smart_alarm script also should be active after booting. To achieve this, the autostart.sh script should be executed automatically after booting. This can be done by adding following two lines at the end of the file /etc/rc.local, but before the line `exit 0`:


`export smart_alarm_path=/home/pi/smart_alarm/smart_alarm`

`. $smart_alarm_path/autostart.sh`


## 9.2 Change Hostname (Optional)

We want to establish a connection to our Raspberry Pi Zero as easy as possible. Therefore we need to change the Pis hostname. Doing so we are able to simply type the Pis hostname in our smartphones (or any other computers) browser.
In order to change your Pis hostname we recommend following [this tutorial](http://www.howtogeek.com/167195/how-to-change-your-raspberry-pi-or-other-linux-devices-hostname/). First you need to edit the following file by typing:

`sudo nano /etc/hosts`

Here you need to edit the last line which starts with `127.0.1.1`. Remove the current hostname `raspberrypi` and add whatever name you want to give to your system. Now edit the file /etc/hostname by typing:

`sudo nano /etc/hostname`

Again replace `raspberrypi` with the name you want to name your Pi. In order to apply the changes type:

`sudo /etc/init.d/hostname.sh`

Since all scripts placed in `/init.d/` are being started after each boot up, your hostname will be the name you chose from now on.


## 9.3 Change Password (Optional)

Changing your user password is easy. Even though this is optional, we recommend doing it. Just type:

`sudo raspi-condig`

Navigate to the option `Change User Password` and follow the instructions. 