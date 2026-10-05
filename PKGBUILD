# Maintainer: Weird Gumi <weirdgumi@tutamail.com>

_name=ast-serialize
pkgname=python-$_name
pkgver=0.12.1
pkgrel=1
pkgdesc='Python bindings for mypy AST serialization'
arch=(x86_64 aarch64 riscv64 loongarch64)
url=https://github.com/mypyc/ast_serialize
license=(MIT)
depends=(llvm-libs musl python)
makedepends=(python-build python-installer python-maturin)
checkdepends=(python-pytest)
source=($pkgname-$pkgver.tar.gz::$url/archive/refs/tags/v$pkgver.tar.gz)
sha256sums=(7e68bb2de5f12fcd5bab59cec9506524798e06e7022234c6941760e46a280474)

prepare() {
  cd ${_name//-/_}-$pkgver
  cargo fetch --locked
}

build() {
  cd ${_name//-/_}-$pkgver
  MATURIN_PEP517_ARGS=--frozen python -m build -wn
}

check() {
  cd ${_name//-/_}-$pkgver
  python -m venv --system-site-packages test-env
  test-env/bin/python -m installer dist/*.whl
  test-env/bin/python -m pytest --ignore crates
}

package() {
  cd ${_name//-/_}-$pkgver
  python -m installer -d "$pkgdir" dist/*.whl

  local sitepkgs=$(python -c 'import sysconfig; print(sysconfig.get_path("purelib"))')
  install -d "$pkgdir"/usr/share/licenses
  ln -s $sitepkgs/${_name//-/_}-$pkgver.dist-info/licenses/LICENSE "$pkgdir"/usr/share/licenses/$pkgname
}
