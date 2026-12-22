<div align="center">

<img src="src-tauri/icons/128x128@2x.png" width="128" alt="">

# Vault

**Archive a YouTube channel you love.**

<a href="https://github.com/andres-al-campos/Vault/releases/latest"><img src="docs/download.svg" height="52" alt="Download for Mac"></a>

Free and open source · Apple silicon · [Build from source](#option-2-build-from-source)

<p><img src="docs/demo.webp" alt="Vault archiving NASA's channel: the ten most popular videos downloading, then one playing"></p>

</div>

See every video on a YouTube channel and download the ones you want. Subscribe to a channel to automatically download its new videos. Open each one in its own tab in the built-in player, which remembers where you left off.

## Why Vault

[Tube Archivist](https://github.com/tubearchivist/tubearchivist) and [Pinchflat](https://github.com/kieraneglin/pinchflat) also archive channels with yt-dlp. They are servers that run in Docker. Vault is for someone with one Mac who wants to watch what they keep:

- **It's an app.** No server, database or Docker to run.
- **You see the whole channel.** What you have and what you don't are side by side, so you can pick videos instead of taking everything. Pinchflat leaves watching to another app; Vault plays what it keeps.
- **The archive is a folder.** A channel's videos, with readable names, and its record of them sit in one folder. Move it to another drive, point Vault at it, and it knows what's there.

## Features

### Channels

- **Add a channel.** Type a handle, a name or a channel ID, or paste an address.
- **Paste a video.** Its channel opens with that video on screen, even a members-only or unlisted one. Nothing downloads until you press its button.
- **Videos, Shorts and Live** each have a tab.
- **Sync.** Fetches the channel's list again and rescans your folder. A video you copied in by hand is recognized by the YouTube ID in its name.
- **Remembered.** Vault reopens on your last channel, with its list and folder.

### Browsing

- **Filters.** Public or Members, and Archived or Not archived, each with a count.
- **Sort.** Newest, oldest, most popular, shortest or longest.
- **Search.** Finds titles with every word you type, in any order.
- **What YouTube lost.** An archived video the channel no longer lists stays, marked "Missing on YT". Unlisted videos and missing files are marked too.

### Downloading

- **One or many.** Download a card, everything the filters leave, or the first 10, 25, 50 or 100 in the order on screen. More than 100 at once asks first.
- **Queue.** Downloads run one at a time. Drag to reorder, pause, cancel or retry. A paused or canceled download carries on from where it stopped.
- **Survives quitting.** Unfinished downloads come back in the same order.
- **YouTube's bot check.** When YouTube stops a download to check for bots, the line waits 1, 5, 15, 30, then 60 minutes between tries. If that doesn't work, the line pauses and says so.
- **Subscribe.** New uploads are queued each time Vault opens, with Videos, Shorts and Live chosen separately. The back catalog is never queued.
- **Counted only when real.** A download is done only once its file is in the folder.

### Watching

- **Tabs.** Each video opens in a tab that keeps its place across tabs and relaunches. A video left within 5 seconds of its end starts over. ⌘-click opens one in the background.
- **Player.** Any format mpv plays, AV1 included. Space or K to play, arrows for 5 seconds, J and L for 10, M to mute, F for full screen.
- **Media keys.** The keyboard's play key, headphone buttons and Control Center work.

## Compatibility

- **Mac:** a Mac with Apple silicon. I haven't tried it on an Intel Mac.
- **Other tools:** Vault uses [yt-dlp](https://github.com/yt-dlp/yt-dlp) to download, ffmpeg to join the video and sound, and mpv to play.
- **YouTube:** Vault depends on yt-dlp keeping up with YouTube. If downloads stop working, update yt-dlp first.

## Getting Started

Both ways need the tools, from [Homebrew](https://brew.sh):

```bash
brew install yt-dlp ffmpeg mpv
```

### Option 1: download

1. Download the zip from the [latest release](https://github.com/andres-al-campos/Vault/releases/latest), unzip it and drag Vault into Applications.
2. Open it. macOS will block it the first time, because Vault isn't notarized: that takes a paid Apple developer account. To open it anyway, click **Done**, go to System Settings → Privacy & Security, scroll down to Security, and click **Open Anyway**. The button stays there for about an hour after you try to open the app. You only do this once per download. If you'd rather not, build it from source (Option 2).
3. Paste a channel's address.

### Option 2: build from source

Needs [Rust](https://rustup.rs) and [Node](https://nodejs.org) 18 or later.

```bash
git clone https://github.com/andres-al-campos/Vault.git
cd Vault
./build.sh
```

`./build.sh` packages Vault, installs it to `/Applications/_vibe_coded` and opens it. `./build.sh dev` opens a window that reloads as you edit.

## Optional Setup

- **Members-only videos:** click the cookie button in the top bar and pick the browser you're signed in to YouTube with. Vault then downloads what your membership covers. This ties those downloads to your account, so use it only when you need it.

## Project Structure

```
Vault/
├── src/             # the screen: channel, queue, library and player rules
├── src-tauri/
│   ├── src/lib.rs     # yt-dlp, the archive, saved state
│   └── src/player.rs  # the player, on mpv
├── tests/           # checks, and a stand-in backend for driving the screen
├── dev/features/    # what each feature does
├── sketches/        # the first design's mockups
└── build.sh         # build, install, check
```

## License

[AGPL-3.0](LICENSE). How it works is in [development](docs/development.md).
