# Maintainer: sjdhome <sjdhoome@gmail.com>
pkgname=alma-bin
pkgver=0.0.147
pkgrel=1
pkgdesc="AI Provider Management Desktop App"
arch=('x86_64')
url="https://github.com/yetone/alma"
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
sha256sums=('3707994f3205a426d9d87185a66f004a23fd2049e3794139512d381e101bda9c')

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
