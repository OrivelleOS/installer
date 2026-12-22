pkgname=orivelle-installer
pkgver=0.1.0
pkgrel=1
pkgdesc='Calamares branding and configuration for OrivelleOS'
arch=('any')
license=('GPL3')
depends=('calamares')
source=('orivelle-installer')
b2sums=('SKIP')

package() {
  install -Dm644 "$srcdir/orivelle-installer/settings.conf" \
    "$pkgdir/etc/calamares/settings.conf"
  cp -a "$srcdir/orivelle-installer/branding" "$pkgdir/usr/share/calamares/"
}

