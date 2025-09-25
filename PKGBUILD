pkgname=assimp
pkgver=6.0.2
pkgrel=1
pkgdesc="Library to import various well-known 3D model formats in an uniform manner"
arch=('x86_64')
url="https://github.com/assimp/assimp"
license=('BSD-3-Clause')
depends=(
    'gcc-libs'
    'glibc'
    'zlib'
)
makedepends=(
    'cmake'
    'ninja'
)
source=(https://github.com/assimp/assimp/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(d1822d9a19c9205d6e8bc533bf897174ddb360ce504680f294170cc1d6319751)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D ASSIMP_BUILD_SAMPLES=OFF
        -D ASSIMP_WARNINGS_AS_ERRORS=OFF
        -D ASSIMP_BUILD_ASSIMP_TOOLS=ON
        -D ASSIMP_BUILD_ZLIB=OFF
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
