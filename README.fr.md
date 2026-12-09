<div align="center">

# 󰗃 omayt — Omarchy YouTube TUI

**Client YouTube de terminal rapide, visuel et sans clé API — conçu pour [Omarchy Linux](https://omarchy.org).**

[English](./README.md) • [Português (Brasil)](./README.pt-BR.md) • **Français**

[![Version](https://img.shields.io/badge/version-v1.6.8-89b4fa?style=for-the-badge)](https://github.com/sabb4th/omayt/releases)
[![Platform](https://img.shields.io/badge/platform-Omarchy%20%7C%20Arch%20Linux-a6e3a1?style=for-the-badge)](https://omarchy.org)
[![Python](https://img.shields.io/badge/python-Zero%20pip%20deps-94e2d5?style=for-the-badge)](./omayt)
[![License](https://img.shields.io/badge/license-MIT-f9e2af?style=for-the-badge)](./LICENSE)

<br />

<img src="assets/preview.png" alt="omayt v1.6.0 — Menu principal sur Omarchy Linux (Catppuccin)" width="100%" />

*Menu principal synchronisé automatiquement avec le thème Omarchy actif.*

</div>

---

## 🚀 Démarrage rapide

```bash
git clone https://github.com/sabb4th/omayt.git && cd omayt && ./install.sh
omayt                      # menu interactif
omayt "omarchy linux"      # recherche YouTube directe
omayt "raimundo/"          # vidéos d'une chaîne
omayt -b                   # ouvrir la Bibliothèque de téléchargements
```

## 🆕 Nouveautés de la v1.6.8

- **Chargement beaucoup plus rapide des vidéos et musiques :** `omayt` résout désormais les URLs de flux directement en mémoire via `yt_dlp` et lance `mpv` avec `--no-ytdl` (évitant le double démarrage wrapper/sous-processus), avec repli automatique sur `ytdl_hook` si nécessaire.
- **Extraction rapide + IPv4 + mise en mémoire tampon à faible latence :** Utilise d'abord des clients YouTube légers (`ios`, `android_vr`, `android`) sans télécharger la page/configs desktop, force IPv4 et règle `mpv` (`--demuxer-readahead-secs=3`, `--demuxer-cache-wait=no`) pour un démarrage plus rapide.
- **Cache d'URLs de flux et préchargement en arrière-plan :** Les flux résolus sont mis en cache (selon l'expiration YouTube) et l'élément suivant de la liste est préchargé pendant la lecture.
- **Cache des cookies Chrome :** Exporte les cookies YouTube une fois toutes les 3 h vers `~/.cache/omayt/youtube_cookies.txt` (`chmod 600`) au lieu de déchiffrer le trousseau GNOME à chaque lecture.

---

## 🎨 S'adapte à votre thème Omarchy

`omayt` lit `~/.local/state/omarchy/current/theme/colors.toml` au démarrage — menu, `fzf`, aperçu et visualiseur Cava adoptent automatiquement votre thème.

| | |
| :---: | :---: |
| <img src="assets/screenshot-catppuccin-latte.png" alt="Catppuccin Latte" width="100%" /><br/>**Catppuccin Latte** | <img src="assets/screenshot-earth.png" alt="Earth" width="100%" /><br/>**Earth** |
| <img src="assets/screenshot-jade-horse.png" alt="Jade Horse" width="100%" /><br/>**Jade Horse** | <img src="assets/screenshot-gruvbox.png" alt="Gruvbox" width="100%" /><br/>**Gruvbox** |

---

## ✨ Points forts

- **Zéro clé API, zéro `pip` :** Un seul exécutable Python s'appuyant sur `yt-dlp`, `fzf`, `mpv` et `ffmpeg`.
- **Vignettes HD (Sixel / Kitty) :** Préchargement parallèle avec encodage direct `libsixel.so.1` (Foot) et `kitten icat` (Kitty/Ghostty), repli `chafa`.
- **Accélération VA-API & Anti-403 :** Exclut AV1 (`[vcodec!^=av01]`), privilégie **H.264/VP9** sur GPU et contourne les erreurs 403 `tv_samsung` via `Ad-Wait Guard`.
- **Visualiseur Cava 60 FPS intégré (`Alt+A`) :** Moteur FFT Radix-2 en Python pur via PipeWire/PulseAudio, 3 styles (`v`) et contrôle IPC `mpv`.
- **Téléchargements & Bibliothèque hors ligne (`Alt+D` / `Ctrl+B` / `omayt -b`) :** Téléchargez en **MP4 (1080p)**, **MP3 (V0)** ou **M4A (AAC)** avec jaquette intégrée (carrée 1:1 pour la musique), tags et chapitres ; onglets (`Tous` / `Vidéos` / `Musique`), playlists (`Alt+P`), réparation (`Alt+R`) et édition de tags (`Alt+E`).
- **Chaînes, filtres & i18n :** Recherche `chaîne/` et `chaîne/sujet`, filtres `Alt+F`, pagination +30 (`Alt+M`) et interface complète **Français / Anglais / Portugais** synchronisée avec Omarchy.

---

## 📦 Installation

**Dépendances (Omarchy / Arch Linux) :**

```bash
omarchy pkg add fzf yt-dlp mpv ffmpeg libsixel
```

*Optionnel :* `wl-clipboard`, `libnotify`, `chafa`, PipeWire/PulseAudio (`pw-record` / `parec`).

- **Script d'installation :** `./install.sh` (installe dans `~/.local/bin/omayt` et configure `yt-dlp`)
- **Paquet Arch :** `makepkg -si`

---

## ⌨️ Raccourcis essentiels

| Contexte | Touche | Action |
| :--- | :--- | :--- |
| **Recherche TUI** | `Enter` / `Alt+A` | Regarder dans **MPV (VA-API)** / écouter dans **Cava** |
| | `Ctrl+S` / `Alt+F` / `Alt+M` | Rechercher / filtrer / charger +30 résultats |
| | `Alt+D` / `Alt+L` | Télécharger (MP4/MP3/M4A + jaquette & tags) / copier le lien |
| | `Ctrl+B` / `Ctrl+H` | Ouvrir la **Bibliothèque** / l'**Historique** |
| **Bibliothèque TUI** | `Enter` / `Alt+A` / `Alt+W` | Lire / Cava / fenêtre MPV |
| | `Alt+T` / `Alt+S` / `Alt+P` | Onglet (Tous/Vidéos/Musique) / trier / tout lire |
| | `Alt+R` / `Alt+E` / `Alt+D` | Réparer jaquette & tags / éditer / supprimer |
| **Lecteur Cava** | `Espace` / `←` `→` / `↑` `↓` | Lecture-pause / ±5s / volume (`m` muet, `v` style, `n`/`b` playlist) |

---

## 🚀 CLI & stockage local

```bash
omayt --filter views "omarchy linux"   # recherche filtrée
omayt --lang en|pt|fr                  # forcer la langue pour un lancement
omayt -H / --history                   # ouvrir l'historique
omayt -b / --library                   # ouvrir la Bibliothèque
omayt --fix-ytdlp                      # appliquer les réglages globaux yt-dlp/mpv
```

- **Téléchargements :** `~/Videos/omayt/` (personnalisable via `OMAYT_DOWNLOAD_DIR`)
- **Cache et config :** `~/.cache/omayt/` et `~/.config/omayt/` (gérables dans `[7] Paramètres & diagnostics`)

---

## 📄 Licence

[MIT](./LICENSE)
