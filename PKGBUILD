# Maintainer: Weird Gumi <weirdgumi@tutamail.com>

pkgname=pi
pkgver=1.12.0
pkgrel=1
pkgdesc='A minimal, extensible agent harness'
arch=(any)
url=https://pi.dev
license=(MIT)
depends=(fd nodejs ripgrep semver)
makedepends=(npm)
optdepends=(npm)
source=(https://github.com/earendil-works/$pkgname/releases/download/v$pkgver/$pkgname-$pkgver-source.tar.gz)
sha256sums=(fd11c78280adc9c2c06e4c013e7639c598d4cc8e9a260c25160c294e7b64689d)

prepare() {
  cd $pkgname-$pkgver
  rm -r packages/tui/native
  npm ci --ignore-scripts
}

build() {
  cd $pkgname-$pkgver
  npm run build -w packages/schema -w packages/telemetry
  npm run build:offline -w packages/ai
  npm run build -w packages/agent -w packages/codemode -w packages/mcp -w packages/tui
  npm run build:unbundled -w packages/coding-agent
}

package() {
  cd $pkgname-$pkgver
  _install_license_ LICENSE

  local node_modules=$(npm root -g)
  npm install --prefix "$pkgdir"/usr/lib --no-save --no-bin-links --install-links ./packages/{schema,telemetry,ai,agent,codemode,mcp,tui,coding-agent}
  rm -r "$pkgdir"$node_modules/{.package-lock.json,semver}

  cd "$pkgdir"/usr
  local package=$node_modules/@earendil-works/$pkgname-coding-agent
  install -d bin share/doc/$pkgname
  ln -s $package/dist/cli.js bin/$pkgname
  ln -s $package/{CHANGELOG,README}.md share/doc/$pkgname
  ln -s $package/{docs/*,examples} share/doc/$pkgname
}
