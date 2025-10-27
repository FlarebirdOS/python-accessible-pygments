pkgname=python-accessible-pygments
pkgver=0.0.5
pkgrel=1
pkgdesc="Collection of accessible pygments styles"
arch=('x86_64')
url="https://github.com/Quansight-Labs/accessible-pygments"
license=('BSD-3-Clause')
depends=(
    'python-pygments'
)
makedepends=(
    'git'
    'python-build'
    'python-hatch-fancy-pypi-readme'
    'python-hatch-vcs'
    'python-hatchling'
    'python-installer'
)
source=(git+ssh://git@github.com/Quansight-Labs/accessible-pygments.git#tag=v${pkgver})
sha256sums=(53743fe56b107fc58b139390567e0e9ccf098a07b5994b0976c25118755673bd)

build() {
    cd ${pkgname#*-}

    python3 -m build --wheel --skip-dependency-check --no-isolation
}

package() {
    cd ${pkgname#*-}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
