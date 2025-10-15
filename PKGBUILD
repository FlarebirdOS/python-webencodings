pkgname=python-webencodings
pkgver=0.5.1
pkgrel=1
pkgdesc="A Python implementation of the WHATWG Encoding standard."
arch=('x86_64')
url="https://github.com/gsnedders/python-webencodings"
license=('BSD-3-Clause')
depends=('python')
makedepends=(
    'python-build'
    'python-installer'
    'python-setuptools'
    'python-wheel'
)
source=(https://github.com/gsnedders/python-webencodings/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(082367f568a7812aa5f6922ffe3d9d027cd83829dc32bcaac4c874eeed618000)

build() {
    cd ${pkgname}-${pkgver}

    python3 -m build --wheel --skip-dependency-check --no-isolation
}

package() {
    cd ${pkgname}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
