# Maintainer: Ben Hart <bensmooth@gmail.com>

pkgname=pacmatic2
pkgver=1.0.0
pkgrel=1
pkgdesc="Show unread Arch news before a pacman upgrade, then offer to merge pacnews"
arch=('any')
url="https://github.com/bensmooth/pacmatic2"
license=('GPL-2.0-or-later')
depends=('pacman' 'bash' 'curl' 'python' 'pacman-contrib')
optdepends=('vim: default diff program for pacdiff'
            'python-html2text: prettier news rendering')
conflicts=('pacmatic')
source=("pacmatic"
        "_pacmatic")
sha256sums=('9b3d0afec6179f10f72c7b7cedfb431075e06cfff8598fe952b52737e1734426'
            'b2ea7ea7b0a45cd21c7631f6320cdafaac7bb4d8d3d32f2a6a9415bddedd0b40')

package() {
  install -Dm0755 pacmatic "$pkgdir/usr/bin/pacmatic"
  install -Dm0644 _pacmatic "$pkgdir/usr/share/zsh/site-functions/_pacmatic"
}

# vim: ts=2 sw=2 et:
