pkgname=kguiaddons
pkgver=6.19.0
pkgrel=1
pkgdesc="Addons to QtGui"
arch=('x86_64')
url="https://community.kde.org/Frameworks"
license=(
    'LGPL-2.0-only'
    'LGPL-3.0-only'
)
groups=('kf6')
depends=(
    'gcc-libs'
    'glibc'
    'libx11'
    'qt6-qtbase'
    'wayland'
)
makedepends=(
    'cmake'
    'doxygen'
    'extra-cmake-modules'
    'plasma-wayland-protocols'
    'python-build'
    'python-pyside6'
    'python-setuptools'
    'qt6-qtdeclarative'
    'qt6-qttools'
    'wayland-protocols'
)
source=(https://download.kde.org/stable/frameworks/${pkgver%.*}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(ac43416c5ba790c898cd3b806c6babe45b41df72ecc65a4328cc1a532ca8a1e6)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D CMAKE_SKIP_INSTALL_RPATH=ON
        -D BUILD_TESTING=OFF
        -D BUILD_PYTHON_BINDINGS=OFF
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
