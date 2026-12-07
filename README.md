# Air Player for Samsung Smart TV

Air Player is an IPTV and media player for Samsung Smart TVs running Tizen. It plays live TV,
movies and series from the playlists you add yourself: an M3U link or an Xtream Codes account
from your provider.

> **Air Player does not provide any channels, streams or subscriptions.** You need your own
> playlist from your provider, and you are responsible for the content you add.

This repository hosts the Samsung Smart TV package of Air Player (`airplayer.wgt`), published in
[Releases](https://github.com/digiplayer001/airplayer.net/releases) for installation with
[Apps2Samsung](https://apps2samsung.com).

Website: [air-player.net](https://air-player.net)

## Features

- Live TV by category, with a TV guide (EPG) and catch-up when your provider offers them
- Movies and series with posters, details and trailers
- Search across live TV, movies and series
- Favorites, and playback that resumes where you stopped
- Subtitles: tracks embedded in the video, and an online subtitle search
- Parental control
- M3U playlists and Xtream Codes accounts, several playlists per device
- Interface in 12 languages: English, French, Spanish, Arabic, German, Italian, Portuguese,
  Turkish, Russian, Romanian, Chinese and Hindi
- Made for the TV remote

## Install with Apps2Samsung

[Apps2Samsung](https://apps2samsung.com) is a free tool that installs apps on Samsung TVs running
Tizen, from an Android phone or a computer.

1. Turn on Developer Mode on the TV and connect Apps2Samsung to it, as explained in the
   Apps2Samsung guide.
2. Find **Air Player** in the **IPTV & Live TV** category of the Apps2Samsung catalog.
   You can also add this repository as a source: on Android, open the **•••** menu, then
   **Add a source**, and paste `https://github.com/digiplayer001/airplayer.net`; on a computer, use
   **Settings › Installing › Your sources**.
3. Select **Install on** followed by the name of your TV.

Step by step guide: [air-player.net/help/samsung](https://air-player.net/help/samsung).

If Air Player from the Samsung store is already on the TV, uninstall it first: the two versions
are signed with different certificates.

## After installation

1. Open Air Player. The home screen shows your MAC address: you need it on
   the website.
2. Add your playlist on [air-player.net/mylist](https://air-player.net/mylist) (an M3U link, or an
   Xtream server with its username and password), or directly in the app, from its home screen.
3. A free trial starts the first time the app connects. After the trial, activate a license on
   [air-player.net/activation](https://air-player.net/activation) (card or PayPal).

## Requirements

- A Samsung Smart TV running Tizen, connected to the internet
- Developer Mode turned on, and a Samsung certificate (Apps2Samsung creates it with your Samsung
  account)

## Network

Air Player connects to:

- **air-player.net**: the playlists and license of your device, and the details of movies and
  series;
- **your provider's servers**: the channels, movies and series you watch;
- **image.tmdb.org**: posters and backdrops;

No code is downloaded after installation: updates come as new releases of this repository.

## Updates

New versions are published in [Releases](https://github.com/digiplayer001/airplayer.net/releases).
Apps2Samsung shows the date of the latest version and installs it over the current one: your
settings and your playlists are kept.

## License and redistribution

Air Player is free to download and closed source: this repository only contains the release
packages and this README. A free trial is included; continued use requires a paid license from
[air-player.net](https://air-player.net/activation).

The author of Air Player allows the
[Tizen Community Packages](https://github.com/Apps2Samsung/tizen-community-packages) catalog and
the tools that use it (Apps2Samsung, TV-Store) to list Air Player, to redistribute the `.wgt`
packages published in the releases of this repository, and to re-sign them with the user's
certificate for installation, without any other modification.

Copyright © Air Player. All rights reserved.

## Support

- Help and installation guides: [air-player.net/help](https://air-player.net/help)
- FAQ: [air-player.net/faq](https://air-player.net/faq)
- Contact: [air-player.net/support](https://air-player.net/support)

## Disclaimer

Air Player is a media player. It does not provide, host or sell any channel, stream or
subscription. Samsung and Tizen are trademarks of Samsung Electronics Co., Ltd. Air Player is not
affiliated with Samsung or with Apps2Samsung.
