<div align="center">

<img src="./omayt.png" alt="omayt logo" width="104" />

# omayt

**A visual YouTube client for the terminal, built for [Omarchy Linux](https://omarchy.org). No API key required.**

**English** • [Português (Brasil)](./README.pt-BR.md) • [Français](./README.fr.md)

[![Version](https://img.shields.io/badge/version-v1.7.0-89b4fa?style=for-the-badge)](https://github.com/sabb4th/omayt/releases)
[![Platform](https://img.shields.io/badge/platform-Omarchy%20%7C%20Arch%20Linux-a6e3a1?style=for-the-badge)](https://omarchy.org)
[![Python](https://img.shields.io/badge/python-Zero%20pip%20deps-94e2d5?style=for-the-badge)](./omayt)
[![License](https://img.shields.io/badge/license-MIT-f9e2af?style=for-the-badge)](./LICENSE)

<br />

<a href="./assets/screenrecording-2026-12-12_14-36-27.mp4"><img src="./assets/demo.gif" alt="Animated preview of the omayt main menu in the Ethereal theme" width="800" /></a>

**[Watch the demo (MP4)](./assets/screenrecording-2026-12-12_14-36-27.mp4)**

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

---

## 🎨 Omarchy themes

The menu, `fzf`, preview pane and Cava visualizer follow your active Omarchy theme. `omayt` reads `~/.local/state/omarchy/current/theme/colors.toml` at startup.

| | |
| :---: | :---: |
| [![omayt main menu in the Last Horizon theme](./assets/screenshot-2026-12-12_14-35-26-omayt.png)](./assets/screenshot-2026-12-12_14-35-26-omayt.png)<br>**Last Horizon** | [![omayt main menu in the Tokyo Night theme](./assets/screenshot-2026-12-12_14-35-51-omayt.png)](./assets/screenshot-2026-12-12_14-35-51-omayt.png)<br>**Tokyo Night** |
| [![omayt main menu in the Gruvbox theme](./assets/screenshot-2026-12-12_14-36-10-omayt.png)](./assets/screenshot-2026-12-12_14-36-10-omayt.png)<br>**Gruvbox** | [![omayt main menu in the Retro 82 theme](./assets/screenshot-2026-12-12_14-37-01-omayt.png)](./assets/screenshot-2026-12-12_14-37-01-omayt.png)<br>**Retro 82** |

*The screenshots and demo were captured on v1.6.9.*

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

## 🆕 What's new in v1.7.0

- The installer and Arch package add **Omayt** to the applications menu and open it in a terminal.
- On Omarchy, the **Papercraft** and **Arcade** icons use the active theme's colors. The script refreshes them during installation. The Arch package applies the selected style at the next Omarchy icon refresh. A default color icon is included.

### v1.6.9

- **Fixed HTTP 403 in Music Mode:** Removed the `ios`/`android` mobile-client shortcut that returned 403 Forbidden audio URLs on VEVO/music videos; in-process resolution now uses `default,-tv_samsung` directly and bumps the stream cache version (`v: 2`) to automatically ignore stale entries.
- **Keeps all v1.6.8 speedups:** In-process `yt_dlp` resolution (`--no-ytdl` in `mpv`), stream URL caching, background prefetch of the next item, cached Chrome cookies, IPv4, and low-latency `mpv` buffering.

---

## 📄 License

[MIT](./LICENSE)
