pkgname=yaml-cpp
pkgver=0.8.0
pkgrel=1
pkgdesc="YAML parser and emitter in C++, written around the YAML 1.2 spec"
arch=('x86_64')
url="https://github.com/jbeder/yaml-cpp"
license=('MIT')
depends=(
    'gcc-libs'
    'glibc'
)
makedepends=(
    'cmake'
    'ninja'
)
source=(https://github.com/jbeder/yaml-cpp/archive/${pkgver}/${pkgname}-${pkgver}.tar.gz
    yaml-cpp-include.patch
    https://github.com/jbeder/yaml-cpp/pull/1211.patch)
sha256sums=(fbe74bbdcee21d656715688706da3c8becfd946d92cd44705cc6098bb23b3a16
    2ba95d0f708758473291aa7f14525e845b11a238488671cfb28b15f21d5a2ade
    b8e003b553009a28f30a5afafe609af17da9f046857a84488003ae418c737f24)

prepare() {
    cd ${pkgname}-${pkgver}

    patch -Np1 -i ${srcdir}/yaml-cpp-include.patch

    # Allow CMake 4.0 build
    patch -Np1 -i ${srcdir}/1211.patch
}

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D BUILD_SHARED_LIBS=ON
        -D YAML_CPP_BUILD_TESTS=ON
        -D YAML_BUILD_SHARED_LIBS=ON
        -D CMAKE_POLICY_VERSION_MINIMUM=3.5
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build

    rm -rf ${pkgdir}/usr/{lib64,lib64/pkgconfig,include}/*{gtest,gmock}*
    rm -rf ${pkgdir}/usr/lib64/cmake/GTest
}
