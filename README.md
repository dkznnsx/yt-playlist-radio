<p align="center">
  <img src="plugins/gta6-custom-radio/yt-playlist-radio.jpeg" alt="YT Playlist Radio logo" width="180">
</p>

# YT Playlist Radio

[English](README.md) · [Português (Brasil)](README.pt-BR.md) · [Español](README.es.md)

Play your YouTube or YouTube Music playlists through a custom GTA VI station in Story Mode. Once configured, the station plays without an open browser window.

[Download the latest ZIP](https://github.com/dkznnsx/yt-playlist-radio/releases/latest)

![YT Playlist Radio selected on the GTA VI radio wheel in a test build](docs/images/radio-wheel.png)

## Install

1. Use a VISE-compatible Windows port of GTA VI build **1.0.2.1**. Install [VISE](https://github.com/letilav0/VISE/releases) in the port if it is missing. Tested with Larp 1.2.1 and VISE 0.3.2.
2. Close the game and extract the ZIP. Copy its `plugins` folder next to your port's executable. On Larp, copy it into `Larp/bin/`, next to `larp.exe`. If you already use GTA6 Custom Radio, back up its plugin and settings before merging.
3. Open `plugins/gta6-custom-radio/youtube.txt` in that same folder. Open the **playlist page** in YouTube or YouTube Music and copy its full address. Use a **`/playlist?list=`** link. When you click a song inside a playlist, YouTube often gives you a **`/watch?v=`** link for that individual video.
4. Add one line per playlist using `Name=URL`. The name appears in the radio HUD. Replace the example name and the full URL with your own. The station stays inactive until you add a playlist link.

```text
Night Drive=https://www.youtube.com/playlist?list=YOUR_PLAYLIST_ID
```

5. Start Story Mode, get in a vehicle, and select **YT Playlist Radio**. The first launch with a playlist downloads the playback tools. Use a public or unlisted playlist that opens without signing in. The radio skips videos YouTube reports as private or unavailable.

## Controls

| Button | Action |
| --- | --- |
| RT + B | Next track |
| RT + X | Previous track |
| Y | Volume up on the radio wheel |
| B | Volume down on the radio wheel |
| LT | Change playlist on the radio wheel when two or more links are configured |

**Random Mix** shuffles tracks from all configured playlists and drops duplicates. The selected playlist keeps running silently when you tune away, so you can tune back into the song already in progress.

## Credits

Based on [GTA6 Custom Radio by kunaiss](https://github.com/kunaiss/GTA-6-Custom-Radio-Station), adapted from [GTA6-FM by mastersword64](https://github.com/mastersword64/GTA6-FM). Built with the [VISE SDK](https://github.com/letilav0/VISE).
