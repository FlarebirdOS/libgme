pkgname=libgme
pkgver=0.6.4
pkgrel=1
pkgdesc="Video game music file emulation/playback library"
arch=(x86_64)
url="https://github.com/libgme/game-music-emu"
license=('LGPL-2.1-or-later')
depends=(
    'gcc-libs'
    'glibc'
    'zlib'
)
makedepends=(
    'cmake'
    'git'
    'ninja'
    'sdl2'
)
source=(git+ssh://git@github.com/libgme/game-music-emu.git#tag=$pkgver)
sha256sums=(2be9bcbf9a1cbc51548da413c60c327543398fdf0ad1fd0959d7f4a035acdbd7)

build() {
    cd game-music-emu

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd game-music-emu

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
