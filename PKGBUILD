# Maintainer: Weird Gumi <weirdgumi@tutamail.com>

pkgname=mypy
pkgver=2.5.0
pkgrel=1
pkgdesc='An optional static type checker for Python'
arch=(any)
url=https://mypy-lang.org
license=(MIT)
depends=(
  python
  python-ast-serialize 
  python-librt
  python-mypy_extensions
  python-pathspec
  python-typing_extensions
)
makedepends=(python-build python-installer python-setuptools)
checkdepends=(
  python-attrs
  python-filelock
  python-lxml
  python-psutil
  python-pytest
  python-pytest-xdist
)
optdepends=(
  'python-lxml: for reports'
  'python-psutil: for dmypy'
  'python-setuptools: for mypyc'
)
# These patches are from downstream.
# 0001: Exclude tests from the wheel.
# 0002: Drop --std=c++11 for C files.
source=(
  $pkgname-$pkgver.tar.gz::https://github.com/python/$pkgname/archive/refs/tags/v$pkgver.tar.gz
  0001-exclude-tests.patch
  0002-drop-cxx11-flag-for-c-files.patch
)
sha256sums=(
  ecb15407528ec30ce3c18155a5c1f0caf882ecd1a951baeab7d480b178fec9cb
  fda06b49fdd70fcba6a88be4d9c92664fce89feac1962b06cab77b9f56255c2c
  c3d52bc68885479239cb98a781e6f8cfcb2e7fad2e64adf960a407ed95b8db14
)

build() {
  _patch_ $pkgname-$pkgver

  cd $pkgname-$pkgver
  python -m build -wnx
}

check() {
  cd $pkgname-$pkgver
  PYTHONPATH=$PWD pytest -ra
}

package() {
  cd $pkgname-$pkgver
  python -m installer -d "$pkgdir" dist/*.whl

  local sitepkgs=$(python -c 'import sysconfig; print(sysconfig.get_path("purelib"))')
  install -d "$pkgdir"/usr/share/licenses
  ln -s $sitepkgs/$pkgname-$pkgver.dist-info/licenses/LICENSE "$pkgdir"/usr/share/licenses/$pkgname
}
