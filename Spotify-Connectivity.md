Spotify is a versatile and open platform for music worldwide. Instead of updating your playlists by copying mp3 files to your Raspberry Pi you are able to use Spotify streaming service to choose your latest playlists to wake you up. To achieve this we are using [Mopidy](https://www.mopidy.com/), an extensible music server written in Python and the dedicated [Mopidy Spotify Extension](https://github.com/mopidy/mopidy-spotify) which will enable us of playing our Spotify tracks via the command line. This instruction will guide you through all necessary steps of how to get Mopidy and Spotify running on your Raspberry Pi. However this instruction was written on Jul 24 2017 and tested for the latest versions at this date. Newer versions might need different settings. If you should run into problems checkout the [Mopidy documentation]https://docs.mopidy.com/en/latest/) as well as the [Mopidy discussion forum](https://discuss.mopidy.com/).


## 1 Install Mopidy and Mopidy-Spotify

At first, we need to get the KEY from mopidy

`wget -q -O - https://apt.mopidy.com/mopidy.gpg | apt-key add -`

Add the source list for Raspbian Jessie:

`wget -q -O /etc/apt/sources.list.d/mopidy.list https://apt.mopidy.com/jessie.list`

Now make sure your Pi is updated to the latest version:

`sudo apt-get update`

If all the aforementioned steps succeed install the required packages:

```
sudo apt-get install mopidy
sudo apt-get install mopidy-spotify
```

After the installation you should be able to run mopidy by typing

`mopidy`

to the command line. The music player server will initialize the config file and print its info messages so you'll be able to see where its config file is located. As default you will find the config file at `/home/pi/.config/mopidy/mopidy.conf`. Reboot your Pi to apply all changes:

`sudo reboot`

In between you also need to authenticate Mopidy to access your Spotify account. Therefore visit [this mopidy authentication page](https://www.mopidy.com/authenticate/#spotify). Follow the steps by logging into your Spotify account and take note of the provided `client_id` and `client_secret`.
Now logged into your Pi again we need to apply some changes to the config file, by typing:

`sudo nano /home/pi/.config/mopidy/mopidy.conf`

First find the section





