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
makedepends=('gcc' 'git' 'make' 'cros-dbus-client-headers' 'cros-protofiles' )
source=(
  "xdg-desktop-portal-ash::git+https://github.com/neo-lacros/xdg-desktop-portal-ash.git#tag=v${pkgver}"
)
sha256sums=('SKIP')

build() {
  # Build images can ship protobuf.pc and protobuf-lite.pc with a Conflicts
  # rule for identical versions; the conflict is spurious for our builds.
  export PKG_CONFIG_IGNORE_CONFLICTS=1
  # libc++ no longer includes <cstring>/<cstdint> transitively.
  export CXXFLAGS="${CXXFLAGS:-} -include cstring -include cstdint"
    make -j"$(nproc)" -C "${srcdir}/xdg-desktop-portal-ash"
}

package() {
    make -C "${srcdir}/xdg-desktop-portal-ash" install DESTDIR="${pkgdir}"
}
