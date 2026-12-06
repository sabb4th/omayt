# Maintainer: sabb4th <eliassabat2@gmail.com>
pkgname=omayt
pkgver=1.6.5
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
source=("https://github.com/sabb4th/omayt/releases/download/v$pkgver/$pkgname-v$pkgver-linux.tar.gz")
sha256sums=('87675eea3182d12dc77d1593627ec2ba0ceae51294896ad131bcc81bcd5be4f4')

package() {
  cd "$srcdir/$pkgname-v$pkgver"
  install -Dm755 omayt "$pkgdir/usr/bin/omayt"
  install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
  install -Dm644 README.md "$pkgdir/usr/share/doc/$pkgname/README.md"
  install -Dm644 README.pt-BR.md "$pkgdir/usr/share/doc/$pkgname/README.pt-BR.md"
  install -Dm644 README.fr.md "$pkgdir/usr/share/doc/$pkgname/README.fr.md"
}
