pkgname=libvorbis
pkgver=1.3.7
pkgrel=1
pkgdesc="Reference implementation of the Ogg Vorbis audio format"
arch=('x86_64')
url="https://www.xiph.org/vorbis"
license=('BSD-3-Clause')
depends=(
    'glibc'
    'libogg'
)
source=(https://github.com/xiph/vorbis/releases/download/v${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(b33cc4934322bcbf6efcbacf49e3ca01aadbea4114ec9589d1b1e9d20f72954b  )

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    install -v -m644 doc/Vorbis* -Dt ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}
}
