<div align="center">

# 󰗃 omayt — Omarchy YouTube TUI

**Cliente de YouTube para terminal rápido, visual e sem API — feito sob medida para o [Omarchy Linux](https://omarchy.org).**

[English](./README.md) • **Português (Brasil)** • [Français](./README.fr.md)

[![Version](https://img.shields.io/badge/version-v1.6.8-89b4fa?style=for-the-badge)](https://github.com/sabb4th/omayt/releases)
[![Platform](https://img.shields.io/badge/platform-Omarchy%20%7C%20Arch%20Linux-a6e3a1?style=for-the-badge)](https://omarchy.org)
[![Python](https://img.shields.io/badge/python-Zero%20pip%20deps-94e2d5?style=for-the-badge)](./omayt)
[![License](https://img.shields.io/badge/license-MIT-f9e2af?style=for-the-badge)](./LICENSE)

<br />

<img src="assets/preview.png" alt="omayt v1.6.0 — Menu Principal no Omarchy Linux (Catppuccin)" width="100%" />

*Menu Principal sincronizado automaticamente com o tema ativo do Omarchy.*

</div>

---

## 🚀 Começo rápido

```bash
git clone https://github.com/sabb4th/omayt.git && cd omayt && ./install.sh
omayt                      # menu interativo
omayt "omarchy linux"      # busca direta no YouTube
omayt "raimundo/"          # todos os vídeos de um canal
omayt -b                   # abre a Biblioteca de downloads
```

## 🆕 Novidades da v1.6.8

- **Carregamento muito mais rápido de vídeos e músicas:** O `omayt` agora resolve as URLs diretas do stream em processo via `yt_dlp` e abre o `mpv` com `--no-ytdl` (eliminando o overhead duplo de wrapper/subprocesso), com fallback automático para `ytdl_hook` quando necessário.
- **Extração rápida + IPv4 + buffer de baixa latência:** Usa clients leves do YouTube (`ios`, `android_vr`, `android`) pulando o download da página/configs desktop, força IPv4 e ajusta o `mpv` (`--demuxer-readahead-secs=3`, `--demuxer-cache-wait=no`) para iniciar a reprodução mais cedo.
- **Cache de URLs de stream e prefetch em background:** As URLs resolvidas ficam em cache (respeitando o `expire` do YouTube) e o próximo vídeo/música da lista já é pré-carregado em segundo plano enquanto o atual toca.
- **Cache de cookies do Chrome:** Exporta os cookies do YouTube uma vez a cada 3h para `~/.cache/omayt/youtube_cookies.txt` (`chmod 600`), evitando descriptografar o GNOME Keyring em toda reprodução.

---

## 🎨 Acompanha o tema do seu Omarchy

O `omayt` lê `~/.local/state/omarchy/current/theme/colors.toml` ao iniciar — menu, `fzf`, preview e visualizador Cava seguem o tema ativo sem configurar nada.

| | |
| :---: | :---: |
| <img src="assets/screenshot-catppuccin-latte.png" alt="Catppuccin Latte" width="100%" /><br/>**Catppuccin Latte** | <img src="assets/screenshot-earth.png" alt="Earth" width="100%" /><br/>**Earth** |
| <img src="assets/screenshot-jade-horse.png" alt="Jade Horse" width="100%" /><br/>**Jade Horse** | <img src="assets/screenshot-gruvbox.png" alt="Gruvbox" width="100%" /><br/>**Gruvbox** |

---

## ✨ Destaques

- **Zero chave de API, zero `pip`:** Um único executável Python usando `yt-dlp`, `fzf`, `mpv` e `ffmpeg`.
- **Thumbnails HD (Sixel / Kitty):** Prefetch paralelo com encoding direto em `libsixel.so.1` (Foot) e `kitten icat` (Kitty/Ghostty), com fallback `chafa`.
- **Aceleração VA-API & Anti-403:** Exclui AV1 (`[vcodec!^=av01]`), prioriza **H.264/VP9** na GPU e contorna bloqueios 403 do perfil `tv_samsung` com `Ad-Wait Guard`.
- **Visualizador Cava 60 FPS embutido (`Alt+A`):** Motor FFT Radix-2 em Python puro capturando PipeWire/PulseAudio, com 3 estilos (`v`) e controle IPC do `mpv`.
- **Downloads & Biblioteca offline (`Alt+D` / `Ctrl+B` / `omayt -b`):** Baixe **MP4 (1080p)**, **MP3 (V0)** ou **M4A (AAC)** com capa embutida (quadrada 1:1 para músicas), tags e capítulos; filtre por aba (`Todos` / `Vídeos` / `Músicas`), toque playlists (`Alt+P`), repare metadados antigos (`Alt+R`) ou edite tags (`Alt+E`).
- **Busca por canal, filtros & i18n:** `canal/` e `canal/termo`, filtros `Alt+F`, paginação +30 (`Alt+M`) e interface completa em **Português / Inglês / Francês** seguindo o idioma do Omarchy.

---

## 📦 Instalação

**Dependências (Omarchy / Arch Linux):**

```bash
omarchy pkg add fzf yt-dlp mpv ffmpeg libsixel
```

*Opcionais:* `wl-clipboard`, `libnotify`, `chafa`, PipeWire/PulseAudio (`pw-record` / `parec`).

- **Script instalador:** `./install.sh` (instala em `~/.local/bin/omayt` e configura o `yt-dlp`)
- **Pacote Arch:** `makepkg -si`

---

## ⌨️ Atalhos essenciais

| Contexto | Tecla | Ação |
| :--- | :--- | :--- |
| **Busca TUI** | `Enter` / `Alt+A` | Assistir no **MPV (VA-API)** / ouvir no **Cava** |
| | `Ctrl+S` / `Alt+F` / `Alt+M` | Buscar no YouTube / filtrar / carregar +30 |
| | `Alt+D` / `Alt+L` | Baixar (MP4/MP3/M4A + capa e tags) / copiar link |
| | `Ctrl+B` / `Ctrl+H` | Abrir **Biblioteca de downloads** / **Histórico** |
| **Biblioteca TUI** | `Enter` / `Alt+A` / `Alt+W` | Reproduzir / Cava / janela MPV |
| | `Alt+T` / `Alt+S` / `Alt+P` | Trocar aba (Todos/Vídeos/Músicas) / ordenar / tocar tudo |
| | `Alt+R` / `Alt+E` / `Alt+D` | Reparar capa e tags / editar metadados / excluir |
| **Player Cava** | `Espaço` / `←` `→` / `↑` `↓` | Play-pause / avançar ±5s / volume (`m` mudo, `v` estilo, `n`/`b` playlist) |

---

## 🚀 CLI & armazenamento local

```bash
omayt --filter views "omarchy linux"   # busca já filtrada
omayt --lang en|pt|fr                  # força o idioma em uma execução
omayt -H / --history                   # abre o histórico
omayt -b / --library                   # abre a Biblioteca de downloads
omayt --fix-ytdlp                      # aplica otimizações globais no yt-dlp e mpv
```

- **Downloads:** `~/Videos/omayt/` (customizável com `OMAYT_DOWNLOAD_DIR`)
- **Cache e config:** `~/.cache/omayt/` e `~/.config/omayt/` (gerenciáveis em `[7] Ajustes & diagnóstico`)

---

## 📄 Licença

[MIT](./LICENSE)
