Only by doing mistakes you really understand how things are running. Check out our collection of troubleshooting we already came across. Also note the [Issues](https://github.com/fgebhart/smart_alarm/issues) section for further troubleshooting. If you cannot find the issue you are working on don't hesitate to [open up a new issue](https://github.com/fgebhart/smart_alarm/issues/new) and we will try to solve it.

***

## After updating & upgrading Raspbian I get an I2C RuntimeError related to the alphanumeric Display

After you updated and upgraded your Pis OS like

```
sudo apt-get update
sudo apt-get upgrade
```

you will realize that your system no longer is able to start the `smart_alarm.py` script since an RuntimeError in `display_class.py`. The complete error looks like:

```
Traceback (most recent call last):
  File "smart_alarm.py", line 461, in <module>
    display = Display()
  File "/home/pi/smart_alarm/smart_alarm/display_class.py", line 32, in __init__
    self.display_lib = AlphaNum4.AlphaNum4()
  File "build/bdist.linux-armv6l/egg/Adafruit_LED_Backpack/AlphaNum4.py", line 131, in __init__
  File "build/bdist.linux-armv6l/egg/Adafruit_LED_Backpack/HT16K33.py", line 47, in __init__
  File "build/bdist.linux-armv6l/egg/Adafruit_GPIO/I2C.py", line 63, in get_i2c_device
  File "build/bdist.linux-armv6l/egg/Adafruit_GPIO/I2C.py", line 55, in get_default_bus
RuntimeError: Could not determine default I2C bus for platform.
```

### Solution:

To solve this problem you need to reinstall the adafruit python GPIO library like described [in the adafruit discussion forum](https://forums.adafruit.com/viewtopic.php?f=24&t=117610).

Try to uninstalling the adafruit gpio library using pip like:

`sudo pip uninstall adafruit-gpio`

and afterwards installing it again, like:

`sudo pip install adafruit-gpio`

This should do the trick! Try running the `smart_alarm.py`-, the `autostart.sh` script or rebooting the Pi.

***

## Running _mopidy_ returns a Frontend Error due to "Address already in use"

If you are trying to install mopidy after you already installed MPD you might get the following error when trying to run `mopidy` in your Pis command line:

```
ERROR    Frontend (MpdFrontend) initialization error: MPD server startup failed: [Errno 98] Address already in use
```

This is caused due to MPD is already up and running on the specified address.

### Solution: 

A quick solution to the problem is manually stopping the MPD. First check if it is really running, by typing:

`sudo service mpd status`

If it is active (running) you might stop via:

`sudo service mpd stop`

Now, one more time run `mopidy`. It should now be possible to use Mopidy as well as the Mopidy Spotify extension.



