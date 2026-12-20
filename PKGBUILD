# Maintainer: Weird Gumi <weirdgumi@tutamail.com>

_name=librt
pkgname=python-$_name
pkgver=0.17.0
pkgrel=1
pkgdesc='Mypyc runtime library'
arch=(x86_64 aarch64 riscv64 loongarch64)
url=https://github.com/mypyc/librt
license=('BSD-3-Clause AND MIT AND PSF-2.0')
depends=(musl python)
makedepends=(python-build python-installer python-setuptools)
checkdepends=(python-mypy_extensions python-pytest)
source=($pkgname-$pkgver.tar.gz::$url/archive/refs/tags/v$pkgver.tar.gz)
sha256sums=(d003365a5a2089a7738a0f84b0511c19ad4be807bb3a96e3893e88bc726a9b7e)

prepare() {
  cd $_name-$pkgver
  cp -r lib-rt/* .
}

build() {
  cd $_name-$pkgver
  python -m build -wn
}

check() {
  cd $_name-$pkgver
  python -m venv --system-site-packages test-env
  test-env/bin/python -m installer dist/*.whl
  test-env/bin/python -m pytest smoke_tests.py
}

package() {
  cd $_name-$pkgver
  python -m installer -d "$pkgdir" dist/*.whl

  local sitepkgs=$(python -c 'import sysconfig; print(sysconfig.get_path("purelib"))')
  install -d "$pkgdir"/usr/share/licenses
  ln -s $sitepkgs/${_name//-/_}-$pkgver.dist-info/licenses/LICENSE "$pkgdir"/usr/share/licenses/$pkgname
}
