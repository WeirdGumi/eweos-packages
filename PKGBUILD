# Maintainer: Weird Gumi <weirdgumi@tutamail.com>

_name=mypy_extensions
pkgname=python-$_name
pkgver=1.2.0
pkgrel=1
pkgdesc='Type system extensions for programs checked with the mypy type checker'
arch=(any)
url=https://github.com/python/mypy_extensions
license=(MIT)
depends=(python)
makedepends=(python-build python-flit-core python-installer python-setuptools)
source=($pkgname-$pkgver.tar.gz::$url/archive/refs/tags/$pkgver.tar.gz)
sha256sums=(3b1f9f34ae82595acc0488dda4f755cf9738d79ec701f00b3addea0af75b534a)

build() {
  cd $_name-$pkgver
  python -m build -wn
}

check() {
  cd $_name-$pkgver
  python -m venv --system-site-packages test-env
  test-env/bin/python -m installer dist/*.whl
  test-env/bin/python tests/testextensions.py 
}

package() {
  cd $_name-$pkgver
  python -m installer -d "$pkgdir" dist/*.whl

  local sitepkgs=$(python -c 'import sysconfig; print(sysconfig.get_path("purelib"))')
  install -d "$pkgdir"/usr/share/licenses
  ln -s $sitepkgs/${_name//-/_}-$pkgver.dist-info/licenses/LICENSE "$pkgdir"/usr/share/licenses/$pkgname
}
