Spotify is a versatile and open platform for music worldwide. Instead of updating your playlists by copying mp3 files to your Raspberry Pi you are able to use Spotify streaming service to choose your latest playlists to wake you up. Please note that this service is only available if you are in possession of a **Spotify Premium account**. To achieve this we are using [Mopidy](https://www.mopidy.com/), an extensible music server written in Python and the dedicated [Mopidy Spotify Extension](https://github.com/mopidy/mopidy-spotify) which will enable us of playing our Spotify tracks via the command line. This instruction will guide you through all necessary steps of how to get Mopidy and Spotify running on your Raspberry Pi. However this instruction was written on Jul 24 2017 and tested for the latest versions at this date. Newer versions might need different settings. If you should run into problems checkout the [Mopidy documentation](https://docs.mopidy.com/en/latest/) as well as the [Mopidy discussion forum](https://discuss.mopidy.com/).

<img src="http://i.imgur.com/aLnFQGv.png" width="500">


## 1. Install Mopidy and Mopidy-Spotify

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

## 2. Configure Mopidy

In between you need to authenticate Mopidy to access your Spotify account. Therefore visit the [mopidy authentication page](https://www.mopidy.com/authenticate/#spotify). Follow the steps by logging into your Spotify account and take note of the provided `client_id` and `client_secret`.

<img src="http://i.imgur.com/OpGdGhl.png" width="500">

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




