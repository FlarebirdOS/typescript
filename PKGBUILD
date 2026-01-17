pkgname=typescript
pkgver=5.9.3
pkgrel=1
pkgdesc="JavaScript with syntax for types"
arch=('x86_64')
url="http://www.typescriptlang.org"
license=('Apache-2.0')
depends=('nodejs')
makedepends=(
    'git'
    'npm'
    'rsync'
)
source=(git+ssh://git@github.com/microsoft/TypeScript.git#tag=v${pkgver})
sha256sums=(40f249b61243ab10671277efb1622cfac38577cd2ce01c9364d182ec1f56b4ab)

prepare() {
    cd TypeScript

    npm ci
}

build() {
    cd TypeScript

    npx hereby LKG
}

package() {
    cd TypeScript

    local mod_dir=/usr/lib64/node_modules/${pkgname}

    install -d ${pkgdir}/{usr/bin,${mod_dir}}

    ln -s ${mod_dir}/bin/{tsc,tsserver} ${pkgdir}/usr/bin

    rsync -r --exclude=.gitattributes bin lib package.json ${pkgdir}/${mod_dir}
}
