<div align="center">

# 󰗃 omayt — Omarchy YouTube TUI

**A fast, visual terminal YouTube client with no API key — built for [Omarchy Linux](https://omarchy.org).**

**English** • [Português (Brasil)](./README.pt-BR.md) • [Français](./README.fr.md)

[![Version](https://img.shields.io/badge/version-v1.6.8-89b4fa?style=for-the-badge)](https://github.com/sabb4th/omayt/releases)
[![Platform](https://img.shields.io/badge/platform-Omarchy%20%7C%20Arch%20Linux-a6e3a1?style=for-the-badge)](https://omarchy.org)
[![Python](https://img.shields.io/badge/python-Zero%20pip%20deps-94e2d5?style=for-the-badge)](./omayt)
[![License](https://img.shields.io/badge/license-MIT-f9e2af?style=for-the-badge)](./LICENSE)

<br />

<img src="assets/preview.png" alt="omayt v1.6.0 — Main menu on Omarchy Linux (Catppuccin)" width="100%" />

*Main menu synced automatically to the active Omarchy theme.*

</div>

---

## 🚀 Quick start

```bash
git clone https://github.com/sabb4th/omayt.git && cd omayt && ./install.sh
omayt                      # interactive menu
omayt "omarchy linux"      # search YouTube directly
omayt "raimundo/"          # list videos from a channel
omayt -b                   # open the Downloads Library
```

## 🆕 What's new in v1.6.8

- **Faster video and music loading:** `omayt` now resolves stream URLs directly in-process with `yt_dlp` and launches `mpv` with `--no-ytdl` (bypassing the double wrapper/subprocess startup), with automatic fallback to `ytdl_hook` when needed.
- **Fast extractor clients + IPv4 + low-latency buffering:** Tries lightweight YouTube clients (`ios`, `android_vr`, `android`) skipping desktop webpage/config fetches first, forces IPv4, and tunes `mpv` (`--demuxer-readahead-secs=3`, `--demuxer-cache-wait=no`) for quicker playback start.
- **Stream URL cache & background prefetch:** Resolved stream URLs are cached in memory and on disk (respecting YouTube's `expire` timestamp), and the next item in the list is prefetched in the background while the current track/video plays.
- **Cached Chrome cookies:** Exports YouTube cookies once every 3 hours to `~/.cache/omayt/youtube_cookies.txt` (`chmod 600`) instead of decrypting GNOME Keyring on every play.

---

## 🎨 Adapts to your Omarchy theme

`omayt` reads `~/.local/state/omarchy/current/theme/colors.toml` at startup — menu, `fzf`, preview pane and Cava visualizer automatically match your theme.

| | |
| :---: | :---: |
| <img src="assets/screenshot-catppuccin-latte.png" alt="Catppuccin Latte" width="100%" /><br/>**Catppuccin Latte** | <img src="assets/screenshot-earth.png" alt="Earth" width="100%" /><br/>**Earth** |
| <img src="assets/screenshot-jade-horse.png" alt="Jade Horse" width="100%" /><br/>**Jade Horse** | <img src="assets/screenshot-gruvbox.png" alt="Gruvbox" width="100%" /><br/>**Gruvbox** |

---

## ✨ Highlights

- **Zero API key, zero `pip` deps:** Single Python script powered by `yt-dlp`, `fzf`, `mpv` and `ffmpeg`.
- **HD thumbnails (Sixel / Kitty):** Parallel prefetch with direct `libsixel.so.1` encoding (Foot) and `kitten icat` (Kitty/Ghostty), plus `chafa` fallback.
- **Hardware-accelerated playback & Anti-403:** Excludes AV1 (`[vcodec!^=av01]`), prefers **H.264/VP9** with **VA-API**, and bypasses `tv_samsung` 403 blocks with an `Ad-Wait Guard`.
- **Built-in 60 FPS Cava visualizer (`Alt+A`):** Pure-Python Radix-2 FFT capturing PipeWire/PulseAudio monitor audio, with 3 visual styles (`v`) and `mpv` IPC controls.
- **Downloads & offline Library (`Alt+D` / `Ctrl+B` / `omayt -b`):** Download **MP4 (1080p)**, **MP3 (V0)** or **M4A (AAC)** with embedded cover art (square-cropped 1:1 for music), tags and chapters; browse by tab (`All` / `Videos` / `Music`), play playlists (`Alt+P`), repair missing metadata (`Alt+R`) or edit tags (`Alt+E`).
- **Channel search, filters & i18n:** `channel/` and `channel/topic` search, `Alt+F` filters, +30 pagination (`Alt+M`), and full **English / Portuguese / French** UI following Omarchy's language.

---

## 📦 Installation

**Dependencies (Omarchy / Arch Linux):**

```bash
omarchy pkg add fzf yt-dlp mpv ffmpeg libsixel
```

*Optional:* `wl-clipboard`, `libnotify`, `chafa`, PipeWire/PulseAudio (`pw-record` / `parec`).

- **Installer script:** `./install.sh` (installs to `~/.local/bin/omayt` and configures `yt-dlp`)
- **Arch package:** `makepkg -si`

---

## ⌨️ Essential shortcuts

| Context | Key | Action |
| :--- | :--- | :--- |
| **Search TUI** | `Enter` / `Alt+A` | Watch in **MPV (VA-API)** / listen in **Cava** |
| | `Ctrl+S` / `Alt+F` / `Alt+M` | Search YouTube / filter / load +30 results |
| | `Alt+D` / `Alt+L` | Download (MP4/MP3/M4A + cover & tags) / copy link |
| | `Ctrl+B` / `Ctrl+H` | Open **Downloads Library** / **Watch History** |
| **Library TUI** | `Enter` / `Alt+A` / `Alt+W` | Smart play / Cava / MPV window |
| | `Alt+T` / `Alt+S` / `Alt+P` | Switch tab (All/Videos/Music) / sort / play all |
| | `Alt+R` / `Alt+E` / `Alt+D` | Repair cover & metadata / edit tags / delete |
| **Cava Player** | `Space` / `←` `→` / `↑` `↓` | Play-pause / seek ±5s / volume (`m` mute, `v` style, `n`/`b` playlist) |

---

## 🚀 CLI & local storage

```bash
omayt --filter views "omarchy linux"   # filtered search
omayt --lang en|pt|fr                  # override UI language for one run
omayt -H / --history                   # open watch history
omayt -b / --library                   # open Downloads Library
omayt --fix-ytdlp                      # apply global yt-dlp & mpv VA-API config
```

- **Downloads:** `~/Videos/omayt/` (override with `OMAYT_DOWNLOAD_DIR`)
- **Cache & config:** `~/.cache/omayt/` and `~/.config/omayt/` (manageable in `[7] Settings & Diagnostics`)

---

## 📄 License

[MIT](./LICENSE)
