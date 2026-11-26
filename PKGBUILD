pkgname=kanatad
pkgver=1.2
pkgrel=2
pkgdesc="A systemd daemon to run the kanata keyboard remapper on the system at boot"
url="https://github.com/c-macgillivary/kanatad"

arch=('any')
depends=('kanata-bin' 'systemd')

source=('kanatad@.service')
sha256sums=('59ef805b1705dec86c8f875cd24fd3262f6df61ed662510225fb13801183731f')

package()
{
  install -Dm644 "$srcdir/kanatad@.service" "$pkgdir/usr/lib/systemd/system/kanatad@.service"
}
