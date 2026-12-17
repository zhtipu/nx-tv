<p align="center"><img src="docs/img/banner.png" alt="NX TV" width="100%"></p>

<p align="center">
<img src="https://img.shields.io/badge/Platform-Nintendo%20Switch-E60012?style=for-the-badge&logo=nintendoswitch&logoColor=white" alt="Platform">
<img src="https://img.shields.io/badge/Version-1.9.0-2563EB?style=for-the-badge" alt="Version">
<img src="https://img.shields.io/badge/License-Apache%202.0-4B5563?style=for-the-badge" alt="License">
</p>

<p align="center">
<a href="https://github.com/zhtipu/nx-tv/releases/latest"><img src="https://img.shields.io/badge/Download-NXTV.nro-DC2626?style=for-the-badge" alt="Download"></a>
</p>

NX TV plays live TV on your Switch. Pick a channel from the guide, search by name, zap with the shoulder buttons, and the app recovers by itself when a stream drops. Add as many TV servers as you like. Each one is just a file you copy to the SD card.

Made by [Zahidul Haque Tipu](https://github.com/zhtipu1).

## A look inside

![Home](docs/img/home.png)
*Home: live news headlines on top, then rows of live channels.*

| | |
|---|---|
| ![Channels](docs/img/channels.png) | ![Sports](docs/img/sports.png) |
| *All channels with logos* | *One tab per category* |
| ![Servers](docs/img/servers.png) | ![Test Lab](docs/img/testlab.png) |
| *Servers: switch each one on or off* | *Test Lab: find the channels that work for you* |

## Features

![Guide](https://img.shields.io/badge/Guide-Sports%20%C2%B7%20News%20%C2%B7%20Bangla%20%C2%B7%20Hindi%20%C2%B7%20Entertainment-2563EB?style=flat-square)
Channels with logos, sorted into five tabs, plus a Home page with live news headlines.

![Search](https://img.shields.io/badge/Search-By%20name-2563EB?style=flat-square)
Find any channel with the on-screen keyboard.

![Test Lab](https://img.shields.io/badge/Test%20Lab-Hide%20dead%20channels-DC2626?style=flat-square)
Checks every channel on your own internet connection and hides the ones that do not work. You see live progress: checked, online and offline.

![Recovery](https://img.shields.io/badge/Recovery-Automatic-16A34A?style=flat-square)
If a channel freezes or goes offline, the app retries it, then tries a backup server, then skips to the next working channel.

![Streams](https://img.shields.io/badge/Streams-Self%20refreshing-16A34A?style=flat-square)
Some servers hand out addresses that expire after a few hours. The app fetches fresh ones quietly every 2 hours, and right away when a channel stops working. You can switch this off in Settings.

![Merging](https://img.shields.io/badge/Channels-Smart%20merging-7C3AED?style=flat-square)
The same channel from different servers shows up once, even when spelled slightly differently. The HD copy is tried first and the others are kept as backups.

![Servers](https://img.shields.io/badge/Servers-Add%20your%20own-7C3AED?style=flat-square)
Playlist, Xtream Codes login, JSON feed, or a file made by the PC tool. Switch each one on or off and rename it.

![Adult](https://img.shields.io/badge/Adult%20channels-Hidden%20by%20default-4B5563?style=flat-square)
One switch in Settings, Tools shows or hides them everywhere.

![Volume](https://img.shields.io/badge/Volume-ZL%20%2F%20ZR-4B5563?style=flat-square)
Change the volume while watching with the triggers.

![SD card](https://img.shields.io/badge/SD%20card-Stays%20light-4B5563?style=flat-square)
Video is buffered in RAM. Nothing is recorded or cached to the card while you watch.

![Updates](https://img.shields.io/badge/Updates-From%20inside%20the%20app-2563EB?style=flat-square)
With a progress bar and a safe fallback.

## Install

![Step 1](https://img.shields.io/badge/1.%20Download-NXTV.nro-2563EB?style=for-the-badge)
![Step 2](https://img.shields.io/badge/2.%20Copy%20to-%2Fswitch%2FNXTV%2F-4B5563?style=for-the-badge)
![Step 3](https://img.shields.io/badge/3.%20Launch-From%20Homebrew%20Menu-16A34A?style=for-the-badge)

1. Download `NXTV.nro` from the [latest release](https://github.com/zhtipu/nx-tv/releases/latest).
2. Copy it to `/switch/NXTV/` on your SD card.
3. Open the Homebrew Menu and launch **NX TV**.

> [!TIP]
> For the best performance, open the Homebrew Menu in full memory mode: hold **R** on a game's icon (title takeover) instead of using the album applet.

> [!NOTE]
> You need a homebrew-enabled Switch and an internet connection.

**Prefer a home screen icon?** [NX Porting Kit](https://github.com/zhtipu/nx-porting-kit) (Windows) builds a standalone NX TV NSP from the latest release. Open its **Apps** tab, click **NX TV** and press **Build NSP** (you need your own `prod.keys`), then install the NSP like any other. On first start the NSP copies the app to `/switch/NXTV/` and runs it from there, so updates and your servers keep working as usual. If you installed the old forwarder, you can delete it.

## Controls

**Everywhere**

| Button | Action |
|---|---|
| ![L R](https://img.shields.io/badge/L%20%2F%20R-4B5563?style=flat-square) | Switch the header page (Home, channels, Settings, About) |
| ![ZL ZR](https://img.shields.io/badge/ZL%20%2F%20ZR-4B5563?style=flat-square) | In Settings: switch between sections |
| ![D-pad](https://img.shields.io/badge/D--pad%20%2F%20stick-4B5563?style=flat-square) | Move inside the page |
| ![A](https://img.shields.io/badge/A-16A34A?style=flat-square) | Select or play |
| ![B](https://img.shields.io/badge/B-DC2626?style=flat-square) | Back |
| ![Plus](https://img.shields.io/badge/%2B-4B5563?style=flat-square) | Search channels |
| ![Minus](https://img.shields.io/badge/%E2%88%92-4B5563?style=flat-square) | Refresh the channel list |

**While watching**

| Button | Action |
|---|---|
| ![L R](https://img.shields.io/badge/L%20%2F%20R-4B5563?style=flat-square) | Previous / next channel (wraps around) |
| ![ZL ZR](https://img.shields.io/badge/ZL%20%2F%20ZR-4B5563?style=flat-square) | Volume down / up (hold to keep going) |
| ![Y](https://img.shields.io/badge/Y-4B5563?style=flat-square) | Show or hide the on-screen display |
| ![X](https://img.shields.io/badge/X-4B5563?style=flat-square) | Player settings |
| ![A](https://img.shields.io/badge/A-16A34A?style=flat-square) | Pause or resume |
| ![B](https://img.shields.io/badge/B-DC2626?style=flat-square) | Back to the channel list |

The on-screen display also has a **Channels** button that opens a full list to jump to any channel.

## Test Lab

Dead channels waste your time. Open **Settings, Test Lab** and press **Start test**. NX TV opens each channel the way the player would, on your own connection, and shows what it is checking right now with running counts of **Checked**, **Online** and **Offline**.

- Choose to test **enabled servers only** or **all servers**.
- Channels that fail are hidden from the guide. If a channel has a working backup on another server, the backup takes over instead of the channel disappearing.
- You can turn hiding off, or clear the results, at any time.
- Run it again whenever your servers change. Results are kept between sessions.

## Adding your own servers

A server is a source of channels. NX TV comes with a few built in, and you can add as many of your own as you want. There are three ways, from easiest to most hands-on.

### 1. Server files from the NX TV Server Tool (easiest)

The [NX TV Server Tool](https://github.com/zhtipu/NXTV-Server-Tool/releases/latest) is a free Windows program that reads a TV server for you and saves it as a single file. See its own guide for the steps. In short:

1. On your PC, open the tool, paste the server's website address and press **Analyze**.
2. Press **Write to SD card** and pick your SD card. The tool saves one file, for example `My_Server.nxtv`, into `/switch/NXTV/servers/`.
3. Put the card back in the Switch and open NX TV. The server appears under **Settings → Your servers**. Press **Reload channels** if its channels are not in the list yet.

What to know:

- **One file per server.** Copy in as many as you have. Nothing is overwritten, and each file is its own server.
- **Plain playlists work too.** Any `.m3u` or `.m3u8` playlist you drop into `/switch/NXTV/servers/` becomes a server named after the file.
- **Removing a server** that came from this folder also deletes its file, so it does not come back.
- **Refreshing a server.** Some servers hand out streams that expire after a few hours. When one stops working, run the tool again and replace the file with the same name.

### 2. Link a file by hand

If a file is somewhere else on the card, open **Settings** and choose **Import a server file**. A small file browser opens. Go into folders with A, go back with the **.. (up)** entry, and pick a `.nxtv`, `.m3u` or `.m3u8` file. The server is added right away. A file linked this way stays where it is.

### 3. Type it in

Under **Your servers**, choose **Add a server** and fill in the form. Three kinds of server are supported:

| Type | What you need |
|---|---|
| **M3U playlist** | The playlist address, an `.m3u` or `.m3u8` link. Optional login, user agent and extra headers. |
| **Xtream Codes** | The server address (for example `http://host:port`), your username and your password. |
| **JSON API** | The API address, the path to the channel list in the response, and the names of the fields that hold each channel's name, stream address, category and logo. |

Use **Test server** to check that it works and see how many channels were found, then **Save**. Typing long addresses with the Switch keyboard is slow, which is why the PC tool above is usually the better choice.

### Managing servers

Open **Settings, Servers**. Highlight a server and press **A** to switch it on or off. Press **X** to rename a built-in server, or to edit or delete one of your own. At least one server always stays on. The same page has switches for using backup servers, for refreshing expired streams automatically, and for reopening the playing stream every 5 minutes (a safety net for audio or video that silently stops, with a brief blip each time; switch it off if you never need it). If two servers carry the same channel, the HD copy is shown first and the other copies are used as backups when it fails.

Channels are sorted into the five tabs by keyword (for example anything with "sport" in its category goes to Sports). Categories the app does not recognise go to Entertainment.

## Updates

NX TV checks GitHub for a newer release when it starts (at most once every 6 hours). If one is found, a message tells you the new version and the download size, and **Download** starts the update. A progress window shows the percentage, size, speed and time left. You can also check by hand from the **About** tab, which tells you if you are already up to date.

- **Safe by design.** The new file is checked before anything is replaced (size and file type), and your current version is kept as `NXTV.nro.old` until the new one has started. If anything goes wrong, your current version stays as it was.
- **Same file, same place.** The update replaces the file you started the app from, under the same name, so shortcuts and forwarders keep working.
- **Restarts by itself** when you opened the app from the Homebrew Menu. Otherwise the window tells you to open it again.
- **Cancel** stops the download and removes the partial file.
- A short log of the update is written to `/switch/NXTV/update.log`, handy if you ever need to report a problem.

## Troubleshooting

**The channel list is empty or a channel will not play.**
Channel availability depends on the servers and on your network. Make sure your Switch is online, then try **Reload channels** in Settings. Some servers may only be reachable from certain networks.

**A server file I copied does not show up.**
Check that it is directly inside `/switch/NXTV/servers/` (not in a subfolder) and ends in `.nxtv`, `.m3u` or `.m3u8`. Restart the app or press **Reload channels**. If it still does not appear, use **Import a server file** in Settings, which tells you why a file cannot be used.

**A channel freezes.**
The app notices after about 15 seconds, reopens the stream, and after three failed tries moves on to the next channel. Picking the channel you are already watching from the list also forces a fresh reopen.

**Streams from one server stopped working after a few hours.**
If **Refresh expired streams automatically** is on in Settings (it is by default), the app refreshes expiring streams by itself every 2 hours and when a channel fails, and shows "Streams expired, refreshing..." while it does. If a server still does not recover, press **Reload channels** in Settings. For servers saved as channel-list files, run the PC tool again and replace the file.

**Video is choppy.**
Launch through title takeover (see Install) so the app gets the full amount of memory.

**Send a log with a bug report.**
Launch with the arguments `-d -o nxtv.log` and attach the file.

<details>
<summary><b>Building from source</b> (for developers)</summary>

You need [devkitPro](https://devkitpro.org/wiki/Getting_Started) with the Switch toolchain.

```bash
sudo dkp-pacman -S switch-dev switch-glfw switch-libwebp switch-curl switch-libmpv switch-libjpeg-turbo switch-sdl2 switch-mesa switch-glad
git clone https://github.com/zhtipu/nx-tv.git --recurse-submodules --shallow-submodules
cd nx-tv
cmake -B build_switch -DPLATFORM_SWITCH=ON
make -C build_switch -j$(nproc) NXTV.nro
```

If the path to your checkout contains a space, add `-DCMAKE_DEPENDS_USE_COMPILER=OFF` to the `cmake` command.

The details of the built-in servers are not stored in this repository. Create `app/include/iptv/secrets.hpp` yourself before building (it is git-ignored) with these constants in the `iptv::secrets` namespace: `FLIX_API_KEY`, `FLIX_USER` and `FLIX_PASS`.

To publish an update, bump the version in `CMakeLists.txt`, build, then create a GitHub release whose tag is the new version (for example `v1.6.0`) and attach the file as `NXTV.nro`. The in-app updater looks for exactly that file name and compares the tag with the installed version.


</details>

## Credits

- Developed by **Zahidul Haque Tipu** ([@zhtipu1](https://github.com/zhtipu1))
- Based on [Switchfin](https://github.com/dragonflylee/switchfin) by dragonflylee, licensed under Apache-2.0
- UI toolkit: [borealis](https://github.com/natinusala/borealis), via [wiliwili](https://github.com/xfangfang/wiliwili)
- Playback: [mpv](https://mpv.io/) and FFmpeg
- Built with [libnx](https://github.com/switchbrew/libnx) and devkitPro

## Disclaimer

NX TV is a player. It does not host, store or provide any video content. You are responsible for making sure you have the right to watch what you stream. This project is not affiliated with or endorsed by Nintendo or any channel or server operator.

## License

Apache License 2.0. See [LICENSE](LICENSE).
