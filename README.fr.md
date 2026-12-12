<div align="center">

# 󰗃 omayt — Omarchy YouTube TUI

**Client YouTube de terminal rapide, visuel et sans clé API — conçu pour [Omarchy Linux](https://omarchy.org).**

[English](./README.md) • [Português (Brasil)](./README.pt-BR.md) • **Français**

[![Version](https://img.shields.io/badge/version-v1.7.0-89b4fa?style=for-the-badge)](https://github.com/sabb4th/omayt/releases)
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

## 🆕 Nouveautés de la v1.7.0

- Le script d’installation et le paquet Arch ajoutent **Omayt** au menu des applications et le lancent dans un terminal.
- Sous Omarchy, les icônes **Papercraft** et **Arcade** reprennent les couleurs du thème actif. Le script actualise les icônes à l’installation. Avec le paquet Arch, le style sélectionné s’applique à la prochaine actualisation des icônes d’Omarchy. Une icône en couleur par défaut est incluse.

### v1.6.9

- **Correction du HTTP 403 en mode musique :** Suppression du raccourci `ios`/`android` qui renvoyait des URLs audio 403 sur les vidéos musicales/VEVO ; la résolution directe utilise désormais `default,-tv_samsung` et versionne le cache (`v: 2`) pour ignorer automatiquement les anciennes entrées.
- **Conserve toutes les optimisations de la v1.6.8 :** Résolution directe via `yt_dlp` (`--no-ytdl` dans `mpv`), cache d'URLs de flux, préchargement en arrière-plan, cache des cookies Chrome, IPv4 et mise en mémoire tampon à faible latence.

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
