Spotify is a versatile and open platform for music worldwide. Instead of updating your playlists by copying mp3 files to your Raspberry Pi you are able to use Spotify streaming service to choose your latest playlists to wake you up. Please note that this service is only available if you are in possession of a **Spotify Premium account**. To achieve this we are using [Mopidy](https://www.mopidy.com/), an extensible music server written in Python and the dedicated [Mopidy Spotify Extension](https://github.com/mopidy/mopidy-spotify) which will enable us of playing our Spotify tracks via the command line. This instruction will guide you through all necessary steps of how to get Mopidy and Spotify running on your Raspberry Pi. However this instruction was written on Jul 24 2017 and tested for the latest versions at this date. Newer versions might need different settings. If you should run into problems checkout the [Mopidy documentation](https://docs.mopidy.com/en/latest/) as well as the [Mopidy discussion forum](https://discuss.mopidy.com/).

<img src="http://i.imgur.com/aLnFQGv.png" width="500">


## 1. Install Mopidy and Mopidy-Spotify


At first, we need to login as root to perform the following two commands. Type

`sudo su`

Now get the KEY from mopidy

`wget -q -O - https://apt.mopidy.com/mopidy.gpg | apt-key add -`

Add the source list for Raspbian Jessie:

`wget -q -O /etc/apt/sources.list.d/mopidy.list https://apt.mopidy.com/jessie.list`

We will log out `root` for sake of security, even though we could use it for the following steps:

`exit`

Once logged in as normal user `pi` we proceed. Now make sure your Pi is updated to the latest version:

`sudo apt-get update`

If all the aforementioned steps succeed, install the required packages:

```
sudo apt-get install mopidy
sudo apt-get install mopidy-spotify
```

After the installation you should be able to run mopidy by typing

`mopidy`

to the command line. The music player server will initialize the config file and print its info messages so you'll be able to see where its config file is located. (If you should run into a Runtime Error due to "Address is already in use" check out the provided [troubleshooting section](https://github.com/fgebhart/smart_alarm/wiki/Troubleshooting#running-mopidy-returns-a-frontend-error-due-to-address-already-in-use)). As default you will find the config file at `/home/pi/.config/mopidy/mopidy.conf`. Reboot your Pi to apply all changes:

`sudo reboot`

## 2. Configure Mopidy

In between you need to authenticate Mopidy to access your Spotify account. Therefore visit the [mopidy authentication page](https://www.mopidy.com/authenticate/#spotify). Follow the steps by logging into your Spotify account and take note of the provided `client_id` and `client_secret`.

<img src="http://i.imgur.com/OpGdGhl.png" width="900">

Now logged into your Pi again we need to apply some changes to the config file, by typing:

`sudo nano /home/pi/.config/mopidy/mopidy.conf`

First find the section labelled with `[spotify]` and apply all needed changes such that it will look like (of course including your Spotify username, password, client_id and client_secret):

```
[spotify]
enabled = true
username = yourusername
password = *********
client_id = ...client_id goes here...
client_secret = ...client_secret goes here...
#bitrate = 160
#volume_normalization = true
#private_session = false
#timeout = 10
#allow_cache = true
#allow_network = true
#allow_playlists = true
#search_album_count = 20
#search_artist_count = 10
#search_track_count = 50
#toplist_countries =
```

In addition we need to edit the section `[mpd]` to be enabled by uncommenting all lines, which will lead you to this:

```
[mpd]
enabled = true
hostname = 127.0.0.1
port = 6600
password =
max_connections = 20
connection_timeout = 60
zeroconf = Mopidy MPD server on $hostname
command_blacklist =
  listall
  listallinfo
default_playlist_scheme = m3u
```

Also find the `[file]` and `[local]` sections and disable them by uncommenting and setting the enabled line to:

`enabled = false`

After doing this you are done configuring mopidy.


## 3. Running Music Player Client via command line

Playing your Spotify tracks will be done a dedicated Music Player Client. If you already completed step [4.5  Install Music Player Client & Daemon](https://github.com/fgebhart/smart_alarm/wiki/4.-Enable-Audio-via-PWM#45-install-music-player-client--daemon) you don't need to install `mpc` again. If not install `mpc` by:

`sudo apt-get install mpc`

As described in [step 4.5](https://github.com/fgebhart/smart_alarm/wiki/4.-Enable-Audio-via-PWM#45-install-music-player-client--daemon) the client is controlled via a set of simple commands. In order to add your Spotify playlist to the `mpc`-playlist you'll need to copy the "Spotify URL". Go to your Spotify App and right click the desired playlist, select "Copy Spotify URL".

<img src="http://i.imgur.com/WAEgqPU.png" width="600">

Now go back to your Raspberry Pi terminal and type:

`mpc clear`

to reset your playlist. Now add your spotify playlist to the mpc playlist by typing:

`mpc add spotify:user:fogmusic:playlist:7A0Z7q3JyYSOmfyRXEkSvn`

If you want to check the content of your mpc playlist hit:

`mpc playlist`

If you made it till here without any errors you are now able to listen to your spotify playlists through the commandline. Simply type the following commands to control the playback:

```
mpc play
mpc pause
mpc stop
mpc next
```

See the following image as an example of how to add your spotify playlist to the mpc playlist:
<img src="http://i.imgur.com/BkSxEC3.png" width="600">


***
... so far the Spotify Connectivity is enabled. But we still need to implement the service to the smartalarm webpage, such that it is easily accessible... to be continued.
