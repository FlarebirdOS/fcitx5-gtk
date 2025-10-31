pkgname=fcitx5-gtk
pkgver=5.1.4
pkgrel=1
pkgdesc="Fcitx5 gtk im module and glib based dbus client library"
arch=('x86_64')
url="https://github.com/fcitx/fcitx5-gtk"
license=('LGPL-2.1-or-later')
groups=('fcitx5-im')
depends=('glib2')
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'git'
    'glib2-devel'
    'gobject-introspection'
    'gtk3'
    'gtk4'
    'ninja'
    'vulkan-headers'
)
source=(git+ssh://git@github.com/fcitx/fcitx5-gtk.git#tag=${pkgver})
sha256sums=(e04a080ffae84bcfc71c88afd3728429cc5cef4f73b76e7c1c230e890f202329)

build() {
    cd ${pkgname}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D BUILD_SHARED_LIBS=ON
        -D ENABLE_GTK2_IM_MODULE=OFF
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
