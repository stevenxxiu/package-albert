# Contributor: Felix Yan <felixonmars@archlinux.org>
# Contributor: Manuel Schneider  <manuelschneid3r at googles mail>

pkgname=albert
pkgver=0.18.4
pkgrel=1
pkgdesc="A sophisticated standalone keyboard launcher"
arch=('x86_64')
url="https://github.com/albertlauncher"
license=('GPL')
depends=('qt6-scxml' 'qt6-svg')
makedepends=('cmake' 'git' 'pybind11')
source=("mirrors/albert::git+https://github.com/albertlauncher/albert.git#tag=v${pkgver}"
        "mirrors/plugins::git+https://github.com/albertlauncher/plugins.git"
        "mirrors/python::git+https://github.com/albertlauncher/python.git"
        "mirrors/QHotkey::git+https://github.com/Skycoder42/QHotkey.git"
        "albert.patch")
sha512sums=('SKIP'
            'SKIP'
            'SKIP'
            'SKIP'
            '97c970be27e603046e88f2350122e43312e48ec5d5f97448f5d2ee8b071f482f14bb2fdfca232d98dda6e7996e961e4ac3f62ea89a277927fbf3f1a603b5e7c0')

prepare() {
  mkdir -p build

  cd "$srcdir/albert"
  git submodule init
  git config submodule.plugins.url "$srcdir/plugins"
  git config submodule.lib/QHotkey.url "$srcdir/QHotkey"
  git -c protocol.file.allow=always submodule update plugins lib/QHotkey

  cd "$srcdir/albert/plugins"
  git submodule init
  git config submodule.python/plugins.url "$srcdir/python"
  git -c protocol.file.allow=always submodule update python/plugins

  cd "$srcdir/albert"
  patch --forward --strip=1 --input="${srcdir}/../albert.patch"
}

build() {
  cd build

  cmake ../$pkgname \
    -DCMAKE_BUILD_TYPE=MinSizeRel \
    -DCMAKE_INSTALL_PREFIX=/usr \
    -DCMAKE_INSTALL_LIBDIR=lib \
    -Wno-dev \
    -DBUILD_WIDGETBOXMODEL=ON \
    -DBUILD_QMLBOXMODEL=ON \
    -DBUILD_APPLICATIONS=ON \
    -DBUILD_CALCULATOR=OFF \
    -DBUILD_CHROMEBOOKMARKS=ON \
    -DBUILD_DEBUG=OFF \
    -DBUILD_FILES=OFF \
    -DBUILD_FIREFOXBOOKMARKS=OFF \
    -DBUILD_HASHGENERATOR=OFF \
    -DBUILD_MPRIS=OFF \
    -DBUILD_PYTHON=ON \
    -DBUILD_SSH=OFF \
    -DBUILD_SYSTEM=ON \
    -DBUILD_TEMPLATE=OFF \
    -DBUILD_TERMINAL=ON \
    -DBUILD_VIRTUALBOX=OFF

  make
}

package() {
  cd build

  make DESTDIR="$pkgdir/" install
}
