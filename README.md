<p align="center">
  <img src="assets/banner.png" alt="Lantern: your own streaming app, on your PC" width="100%">
</p>

<p align="center">
  <a href="https://github.com/SysKeyyyJS/lantern-releases/releases/latest"><img src="https://img.shields.io/github/v/release/SysKeyyyJS/lantern-releases?style=for-the-badge&label=latest&color=f5a83b&labelColor=0b0f17" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0b0f17?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10 and 11">
  <a href="https://github.com/SysKeyyyJS/lantern-releases/releases"><img src="https://img.shields.io/github/downloads/SysKeyyyJS/lantern-releases/total?style=for-the-badge&color=6fd3a0&labelColor=0b0f17" alt="Downloads"></a>
</p>

<h3 align="center">
  <a href="https://github.com/SysKeyyyJS/lantern-releases/releases/latest">⬇&nbsp; Download Lantern for Windows</a>
</h3>

<p align="center">
  Lantern turns the videos on your PC into a Netflix-style library: posters, seasons, <i>Continue Watching</i>, and a player built right in.<br>
  Episodes you don't have yet can stream from torrent sources you add, behind your VPN.
</p>

<br>

<p align="center">
  <img src="assets/home.png" alt="Lantern's home screen" width="92%">
</p>

---

## ✨ Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎬 A player built in</h3>
      Episodes play right inside the app window, with Lantern's own controls, audio and subtitle menus, and an <b>Up next</b> countdown that rolls into the next episode. MKV, AC3, DTS, XviD and other formats play without installing anything else.
    </td>
    <td width="50%"><img src="assets/player.png" alt="The built-in player with subtitles"></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/episodes.png" alt="Episodes with stream-or-download advice"></td>
    <td width="50%" valign="top">
      <h3>📡 Stream now, or download first?</h3>
      Press play on an episode you don't have, and it streams while it downloads. Lantern compares the torrent's speed with what the video needs. It tells you whether streaming will be smooth, how long to wait so it never pauses, or that it's better to <b>download it for later</b>, with a notification when it's ready.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🛡️ VPN-first by design</h3>
      Lantern won't touch the torrent network unless <b>Mullvad VPN</b> is connected. It can either ask you to connect or connect for you. If the VPN drops, every torrent stops immediately and resumes when the VPN is back.
      <br><br>
      <h3>⚡ Works with qBittorrent</h3>
      Use your own qBittorrent for the best speeds, or Lantern's built-in engine, with nothing extra to install.
    </td>
    <td width="50%"><img src="assets/settings.png" alt="Settings: torrent engine and VPN protection"></td>
  </tr>
</table>

**And also:**
- 🎮 **Discord Rich Presence:** shows "Watching Lantern" with the show, episode and a time bar
- 🖼️ **Posters and descriptions** from TMDB (optional, free API key)
- ⏯️ **Resume anywhere:** Continue Watching, watched marks and per-episode progress
- 🔄 **Updates itself:** new versions download in the background and install when you restart

<p align="center">
  <img src="assets/show.png" alt="A show page" width="92%">
</p>

---

## 📥 Install

1. Download **`Lantern-Setup-x.y.z.exe`** from the [latest release](https://github.com/SysKeyyyJS/lantern-releases/releases/latest).
2. Run it. Windows may show *"Windows protected your PC"*, because Lantern isn't code-signed. Click **More info → Run anyway**.
3. Choose an install folder (the default is fine). Lantern opens when setup finishes, and you'll find it in the Start menu and on your desktop.

That's it. Lantern keeps itself up to date from here on.

## 🚀 Getting started

Open **Settings** (⚙, top right):

| Setting | What to do |
| --- | --- |
| **Library** | Add the folders that hold your videos. Lantern reads names like `Show.S01E02.mkv` or `Show/Season 1/02.mkv`. |
| **Torrent engine** | Choose **qBittorrent** (recommended) and turn on its Web UI: *Tools → Options → Web UI*. Then click **Test connection**. Or choose **Built-in**. |
| **VPN protection** | **Require VPN** (Lantern asks you to connect first) or **Auto-connect** (Lantern connects Mullvad for you). |
| **Discord** | Paste the Application ID of a Discord app named "Lantern" (from discord.com/developers). |
| **Posters** | Paste a free TMDB API key for real artwork and episode descriptions. |

To add something you don't have yet, go to **Sources**, paste a magnet link or choose a `.torrent` file, and give it a title. Its episodes appear in your library, ready to stream or download.

## ⌨️ Player shortcuts

| Key | Action | | Key | Action |
| --- | --- | --- | --- | --- |
| <kbd>Space</kbd> | Play / pause | | <kbd>F</kbd> | Fullscreen |
| <kbd>←</kbd> <kbd>→</kbd> | Back / forward 10s (<kbd>Shift</kbd>: 30s) | | <kbd>C</kbd> | Cycle subtitles |
| <kbd>↑</kbd> <kbd>↓</kbd> | Volume | | <kbd>N</kbd> | Next episode |
| <kbd>M</kbd> | Mute | | <kbd>Esc</kbd> | Leave fullscreen / close |

## ❓ Troubleshooting

<details>
<summary><b>Windows says "Windows protected your PC"</b></summary>

Lantern isn't signed with a paid code-signing certificate, so Windows SmartScreen warns about it. Click **More info → Run anyway**.
</details>

<details>
<summary><b>"Can't reach qBittorrent"</b></summary>

Make sure qBittorrent is running and its Web UI is on (*Tools → Options → Web UI*). The address in Lantern should match qBittorrent's port (default `http://127.0.0.1:8080`). Use the username and password you set there, or tick *Bypass authentication for clients on localhost*.
</details>

<details>
<summary><b>A torrent won't start, or streaming keeps pausing</b></summary>

Check the Downloads page: it shows connected peers and speed. When streaming can't keep up, the player offers to wait just long enough for smooth playback, or to download the episode for later. With qBittorrent, also check that it's bound to your Mullvad adapter (*Tools → Options → Advanced → Network interface*).
</details>

<details>
<summary><b>A file won't play, or its subtitles don't show</b></summary>

Image-based subtitles (Blu-ray PGS, DVD VobSub) aren't supported in Lantern's player. Choose **Open in mpv** from the subtitle menu (it needs <a href="https://mpv.io">mpv</a> installed). Any file the player can't handle gets the same button. You can also make mpv the default in *Settings → Player*.
</details>

<details>
<summary><b>Where is my data?</b></summary>

Settings, sources and watch progress are stored in `%APPDATA%\lantern`. Uninstalling Lantern keeps them.
</details>

---

<p><sub>⚠️ Lantern is a media player and download manager. Only download content you have the right to download. While torrenting, peers can see your IP address, which is why Lantern is built around a VPN.</sub></p>
<p><sub>Screenshots show a demo library of made-up shows with artwork generated for this page.</sub></p>
