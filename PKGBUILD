pkgname=nghttp3
pkgver=1.14.0
pkgrel=1
pkgdesc="HTTP/3 library written in C"
arch=('x86_64')
url="https://github.com/ngtcp2/nghttp3"
license=('MIT')
depends=('glibc')
provides=('libnghttp3.so')
source=(https://github.com/ngtcp2/nghttp3/releases/download/v${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(b3083dae2ff30cf00d24d5fedd432479532c7b17d993d384103527b36c1ec82d)

prepare() {
    cd ${pkgname}-${pkgver}

    autoreconf -i
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}

