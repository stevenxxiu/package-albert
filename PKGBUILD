# Maintainer: Evgenii Alekseev
# Contributor: Felix Yan <felixonmars@archlinux.org>
# Contributor: Manuel Schneider  <manuelschneid3r at googles mail>

pkgname=albert
pkgver=34.0.1
pkgrel=2
pkgdesc="A sophisticated standalone keyboard launcher"
arch=('x86_64')
url="https://github.com/albertlauncher"
license=('custom')
depends=('hicolor-icon-theme' 'qt6-scxml' 'qt6-svg')
makedepends=('cmake' 'git' 'pybind11' 'python' 'qcoro' 'qtkeychain-qt6' 'qt6-tools')
optdepends=('libarchive: documentation plugin'
            'python: python extension')
source=("https://github.com/albertlauncher/albert/releases/download/v${pkgver}/v${pkgver}.tar.gz")
sha512sums=('50804ce4e7a99f382a188ec43654cc93dbb25b35600793ac617842cf8e8af3b54689928d69fb1d43d4952f264e2ae6a45522c935f76f548aaafb25f3e620d6c1')

prepare() {
  cd "$srcdir/albert/plugins/python/"
  patch --forward --strip=1 --input="${srcdir}/../0001-revert-allow-site_import.patch"

  cd "$srcdir/albert/plugins/widgetsboxmodel/"
  patch --forward --strip=1 --input="${srcdir}/../0001-feat-support-rich-text.patch"
  patch --forward --strip=1 --input="${srcdir}/../0002-feat-add-Vim-keybinds-to-go-page-up-down-delete.patch"
  patch --forward --strip=1 --input="${srcdir}/../0003-feat-remove-settings-button-fade-animation.patch"
}

build() {
  mkdir -p build
  cd build

  cmake ../$pkgname \
    -DCMAKE_BUILD_TYPE=MinSizeRel \
    -DCMAKE_INSTALL_PREFIX=/usr \
    -DCMAKE_INSTALL_LIBDIR=lib \
    -DCMAKE_FIND_PACKAGE_RESOLVE_SYMLINKS=ON \
    -DQHOTKEY_INSTALL=OFF \
    -DBUILD_PLUGIN_APPLICATIONS=ON \
    -DBUILD_PLUGIN_CAFFEINE=ON \
    -DBUILD_PLUGIN_CALCULATOR-QALCULATE=OFF \
    -DBUILD_PLUGIN_CHROMIUM=ON \
    -DBUILD_PLUGIN_CLIPBOARD=ON \
    -DBUILD_PLUGIN_DATETIME=ON \
    -DBUILD_PLUGIN_DEBUG=OFF \
    -DBUILD_PLUGIN_DICTIONARY=OFF \
    -DBUILD_PLUGIN_DOCS=OFF \
    -DBUILD_PLUGIN_FILES=ON \
    -DBUILD_PLUGIN_GITHUB=ON \
    -DBUILD_PLUGIN_HASH=ON \
    -DBUILD_PLUGIN_MEDIAREMOTE=ON \
    -DBUILD_PLUGIN_OBSIDIAN=ON \
    -DBUILD_PLUGIN_PATH=ON \
    -DBUILD_PLUGIN_PYTHON=ON \
    -DBUILD_PLUGIN_SNIPPETS=ON \
    -DBUILD_PLUGIN_SPOTIFY=ON \
    -DBUILD_PLUGIN_SSH=ON \
    -DBUILD_PLUGIN_SYSTEM=ON \
    -DBUILD_PLUGIN_TIMER=ON \
    -DBUILD_PLUGIN_TIMEZONES=ON \
    -DBUILD_PLUGIN_URLHANDLER=ON \
    -DBUILD_PLUGIN_VPN=ON \
    -DBUILD_PLUGIN_WEBSEARCH=ON \
    -DBUILD_PLUGIN_WIDGETSBOXMODEL=ON \
    -DBUILD_PLUGIN_WIDGETSBOXMODEL-QSS=ON

  make
}


package() {
  cd build

  make DESTDIR="$pkgdir" install
  install -Dm644 "$srcdir/$pkgname/LICENSE.md" "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
