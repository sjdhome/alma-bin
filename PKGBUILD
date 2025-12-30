# Maintainer: sjdhome <sjdhoome@gmail.com>
pkgname=alma-bin
pkgver=0.0.163
pkgrel=1
pkgdesc="AI Provider Management Desktop App"
arch=('x86_64')
url="https://github.com/yetone/alma-releases"
license=('MIT')
depends=(
    'gtk3'
    'libnotify'
    'nss'
    'libxss'
    'libxtst'
    'xdg-utils'
    'at-spi2-core'
    'util-linux-libs'
    'libsecret'
    'libappindicator-gtk3'
)
provides=('alma')
conflicts=('alma')
options=('!strip' '!debug')
source=("${pkgname}-${pkgver}.deb::https://github.com/yetone/alma-releases/releases/download/v${pkgver}/alma-${pkgver}-linux-amd64.deb")
sha256sums=('54451ea3bef583b281fc8f8c33f3a630cffd97242f64ff7664b7c5ff8edfa9f5')

package() {
    # Extract data from deb
    bsdtar -xf data.tar.xz -C "${pkgdir}/"

    # Fix permissions
    chmod 755 "${pkgdir}/opt/Alma/alma"
    chmod 4755 "${pkgdir}/opt/Alma/chrome-sandbox"

    # Create /usr/bin symlink
    install -dm755 "${pkgdir}/usr/bin"
    ln -sf "/opt/Alma/alma" "${pkgdir}/usr/bin/alma"
}
