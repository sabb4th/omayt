# Maintainer: sabb4th <eliassabat2@gmail.com>
pkgname=omayt
pkgver=1.7.0
pkgrel=1
pkgdesc="Omarchy YouTube TUI with Sixel/Kitty HD thumbnails, Cava FFT, and VA-API"
arch=('any')
url="https://github.com/sabb4th/omayt"
license=('MIT')
depends=('python' 'fzf>=0.67.0' 'yt-dlp' 'mpv' 'ffmpeg' 'libsixel')
optdepends=(
  'python-secretstorage: Chrome playback authentication with GNOME Keyring'
  'chafa: fallback terminal graphics renderer'
  'wl-clipboard: copy video URLs to Wayland clipboard'
  'libnotify: desktop notifications when copying links'
)
source=(
  "https://github.com/sabb4th/omayt/releases/download/v$pkgver/$pkgname-v$pkgver-linux.tar.gz"
  'omayt.desktop'
  'omayt.png'
  'omayt-papercraft.svg.tpl'
  'omayt-arcade.svg.tpl'
)
sha256sums=(
  '7f570a08216d2b863139da5c00190453935caf0ac45344479992a67ce7c97d60'
  '76316d9c0d50bf854b25ae00ff975fd8726313667c4518f16af222f27b03ae88'
  'bdf9e7d60adfa2ae477f2e01942d49591e7407bfb39ab57a7fdcf4efcd3fbecf'
  '9c23e8b6454d799a64b9c94365f21b755255b2a2bf016e53af4b10cb02df08ca'
  '8f3ada001e24659a791cd07e75eaf5faec54e08c6421700b4054a0123d016da2'
)

package() {
  cd "$srcdir/$pkgname-v$pkgver"
  install -Dm755 omayt "$pkgdir/usr/bin/omayt"
  install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
  install -Dm644 README.md "$pkgdir/usr/share/doc/$pkgname/README.md"
  install -Dm644 README.pt-BR.md "$pkgdir/usr/share/doc/$pkgname/README.pt-BR.md"
  install -Dm644 README.fr.md "$pkgdir/usr/share/doc/$pkgname/README.fr.md"
  install -Dm644 "$srcdir/omayt.desktop" "$pkgdir/usr/share/applications/omayt.desktop"
  install -Dm644 "$srcdir/omayt.png" "$pkgdir/usr/share/icons/hicolor/256x256/apps/omayt.png"
  install -Dm644 "$srcdir/omayt-papercraft.svg.tpl" "$pkgdir/usr/share/omarchy/icons/papercraft/omayt.svg.tpl"
  install -Dm644 "$srcdir/omayt-arcade.svg.tpl" "$pkgdir/usr/share/omarchy/icons/arcade/omayt.svg.tpl"
}
