# xdg-desktop-portal-ash: FreeDesktop XDG Desktop Portal backend for the
# ChromiumOS Ash DE.
#
# Hygiene (see aur/PKGBUILD.template): deterministic package() with no if
# blocks and no "|| true"; every artifact is installed explicitly.

pkgname=xdg-desktop-portal-ash
pkgver=1.0
pkgrel=1
pkgdesc='FreeDesktop XDG Desktop Portal backend for the ChromiumOS Ash DE'
arch=('x86_64' 'aarch64' 'i686' 'riscv64')
url='https://github.com/neo-lacros/xdg-desktop-portal-ash'
license=('MIT')
depends=('dbus')
makedepends=('gcc' 'git' 'make')
source=(
  "xdg-desktop-portal-ash::git+https://github.com/neo-lacros/xdg-desktop-portal-ash.git#tag=v${pkgver}"
)
sha256sums=('SKIP')

build() {
    make -j"$(nproc)" -C "${srcdir}/xdg-desktop-portal-ash"
}

package() {
    make -C "${srcdir}/xdg-desktop-portal-ash" install DESTDIR="${pkgdir}"
}
