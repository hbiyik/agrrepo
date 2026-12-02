_codename=Piers
_gitname=xbmc
_ff_branch="9.0"

pkgname=kodi-mpp-git
pkgver=r74030.69fd7fb484
pkgrel=1
arch=('armv7h' 'aarch64' 'x86_64')
url="https://kodi.tv"
license=('GPL2')
pkgdesc="Kodi ${_codename} with rockchip MPP based VPU decoding support (${_codename})"

makedepends=(
  cmake doxygen ghostscript git glew gperf graphviz gtest
  libmodplug libmpeg2 meson nasm nlohmann-json python-setuptools
  swig upower wayland-protocols
  'gitweb-dlagent>=0.3'
)

depends=(
  avahi bluez-libs curl dav1d exiv2 fmt giflib hicolor-icon-theme
  lcms2 libass libbluray libcdio libcec libdisplay-info libgl
  libinput libjpeg-turbo libmicrohttpd libnfs libpipewire libpng
  libpulse libva libxkbcommon libxrandr libxslt lirc lzo
  mariadb-libs mesa mpp pcre2 pipewire python-pillow
  python-pybluez python-pycryptodomex python-simplejson smbclient
  sndio spdlog sqlite taglib tinyxml tinyxml2 waylandpp
)

optdepends=(
  'bluez: Blutooth support'
  'python-pybluez: Bluetooth support'
  'pulseaudio: PulseAudio support'
  'pipewire: PipeWire support'
  'upower: Display battery level'
)

provides=('kodi' 'kodipiers' 'kodi-mpp' 'kodi-piers-mpp' 'kodi-dev' 'kodi-piers-dev')
conflicts=('kodi' 'kodi-dev' 'kodi-eventclients' 'kodi-tools-texturepacker')
options=(!lto strip)

_libdvdcss_version="1.5.0"
_libdvdnav_version="7.0.0"
_libdvdread_version="7.0.1"
_crossguid_version="ca1bf4b810e2d188d04cb6286f957008ee1b7681"
_fstrcmp_version="0.7.D001"
_flatbuffers_version="23.3.3"
_libudfread_version="1.2.0"

_cmake_release_type=Release

DLAGENTS+=('gitweb-dlagent::/usr/bin/gitweb-dlagent sync %u')
_url_kodi="gitweb-dlagent://github.com/xbmc/xbmc.git#branch=${_codename}"
_url_ffmpeg="gitweb-dlagent://github.com/nyanmisaka/ffmpeg-rockchip.git#branch=${_ff_branch}"

source=(
  "$_url_kodi"
  "$_url_ffmpeg"
  "kodi-001-ffmpeg-buildsys.patch"
  "none.patch"
  "https://mirrors.kodi.tv/build-deps/sources/libdvdcss-$_libdvdcss_version.tar.bz2"
  "https://mirrors.kodi.tv/build-deps/sources/libdvdnav-$_libdvdnav_version.tar.bz2"
  "https://mirrors.kodi.tv/build-deps/sources/libdvdread-$_libdvdread_version.tar.bz2"
  "https://mirrors.kodi.tv/build-deps/sources/crossguid-$_crossguid_version.tar.gz"
  "https://mirrors.kodi.tv/build-deps/sources/fstrcmp-$_fstrcmp_version.tar.gz"
  "https://mirrors.kodi.tv/build-deps/sources/flatbuffers-$_flatbuffers_version.tar.gz"
  "https://mirrors.kodi.tv/build-deps/sources/libudfread-$_libudfread_version.tar.bz2"
)
noextract=(
  "libdvdcss-$_libdvdcss_version.tar.bz2"
  "libdvdnav-$_libdvdnav_version.tar.bz2"
  "libdvdread-$_libdvdread_version.tar.bz2"
  "crossguid-$_crossguid_version.tar.gz"
  "fstrcmp-$_fstrcmp_version.tar.gz"
  "flatbuffers-$_flatbuffers_version.tar.gz"
  "libudfread-$_libudfread_version.tar.bz2"
)

b2sums=('SKIP'
        'SKIP'
        'SKIP'
        'SKIP'
        '0fbaf0fef65c9c538100cc48257c0cbf52c4d6b45bc90b2373ebcf4c12405f506260a04d21dd85172f80964d9ec70397f680795f892a318ade2b89fe351eb2db'
        'f6e5cd2ae45d61392fa2c1c01dd0eb7bc1f0ab8d2fe5153f44107eaf3e12b78b96482ad3f54dd1cabb92cb456f204927f179f133f88f1598949438067516aca5'
        'b4d7f6e760100a55b96e412b0e36196f82c508c97a53f96f84013b5427a4add1ae7ae02db43dace6429b98f3bedf5baaf118219701255c1475c4505c021bbdf9'
        '0f78a8ab5a420297f666b3b8156d499a9141ec25c049d4d2bb2ba594dc585abe211a149b83c605cce4f5530207231a065d5f3a87a0c969781de8c6381afa2527'
        'a8b68fcb8613f0d30e5ff7b862b37408472162585ca71cdff328e3299ff50476fd265467bbd77b352b22bb88c590969044f74d91c5468475504568fd269fa69e'
        'be5e3c8ea81ce4b6f2e2c1b2f22e1172434c435f096fa7dade060578c506cff0310e3e2ef0627e26ce2be44f740652eb9a8e1b63578c18f430f7925820f04e66'
        '954caea7ae3cc91034ce1ba802e445f4989b9a75ec34b9373b523a312d7ed6296f14c32579edb5ef094379fbd1f48dd94d7dbc9a34ecdb263d765c23b63a81d4')

pkgver() {
  cd "${srcdir}/${_gitname}"
  _kcommits=$(gitweb-dlagent version ${_url_kodi} --pattern \{revision\})
  _kcommit=$(gitweb-dlagent version ${_url_kodi} --pattern \{commit:.10s\})
  printf "r%s.%s" $_kcommits $fcommits $_kcommit
}

prepare() {
  mkdir -p "$srcdir/kodi-build"
  mkdir -p "$srcdir/tmp"

  cd "$srcdir/$_gitname"
  rm -rf system/certs # remove not needed cacert
  for p in ../kodi-*.patch; do
    [ -e "$p" ] || continue
    echo "Applying Kodi patch: ${p}"
    patch -p1 -N -i $p
  done

  cd "$srcdir/ffmpeg-rockchip"
  for p in ../ffmpeg-*.patch; do
    [ -e "$p" ] || continue
    echo "Applying FFMpeg patch: ${p}"
    patch -p1 -N -i $p
  done
  
  cp -f $srcdir/none.patch $srcdir/xbmc/tools/depends/target/ffmpeg/001-ffmpeg-all-libpostproc-plugin.patch
}

build() {
  cd "$srcdir/kodi-build"
  
  # disable https://rfc.archlinux.page/0023-pack-relative-relocs/
  export LDFLAGS=${LDFLAGS/-Wl,-z,pack-relative-relocs}

  _args=(
    -DCMAKE_BUILD_TYPE=$_cmake_release_type
    -DFFMPEG_URL="${srcdir}/ffmpeg-rockchip"
    -DAPP_RENDER_SYSTEM=gles
    -DCMAKE_INSTALL_PREFIX=/usr
    -DCMAKE_INSTALL_LIBDIR=/usr/lib
    -DENABLE_AIRTUNES=OFF
    -DENABLE_PLIST=OFF
    -DENABLE_AVAHI=ON
    -DENABLE_BLURAY=ON
    -DENABLE_CEC=ON
    -DENABLE_DBUS=ON
    -DENABLE_DVDCSS=ON
    -DENABLE_EGL=ON
    -DENABLE_EVENTCLIENTS=ON
    -DENABLE_MICROHTTPD=ON
    -DENABLE_MYSQLCLIENT=ON
    -DENABLE_NFS=ON
    -DENABLE_OPTICAL=ON
    -DENABLE_SMBCLIENT=ON
    -DENABLE_UDEV=ON
    -DENABLE_UPNP=ON
    -DENABLE_VAAPI=ON
    -DENABLE_VDPAU=ON
    -DENABLE_XSLT=ON
    -DENABLE_LIRCCLIENT=ON
    -DENABLE_INTERNAL_FFMPEG=ON
    -DENABLE_INTERNAL_CROSSGUID=ON
    -DENABLE_INTERNAL_FSTRCMP=ON
    -DENABLE_INTERNAL_FLATBUFFERS=ON
    -DENABLE_INTERNAL_UDFREAD=ON
    -DDISABLE_FFMPEG_SOURCE_PLUGINS=ON
    -DLIBDVDCSS_URL="$srcdir/libdvdcss-$_libdvdcss_version.tar.bz2"
    -DLIBDVDNAV_URL="$srcdir/libdvdnav-$_libdvdnav_version.tar.bz2"
    -DLIBDVDREAD_URL="$srcdir/libdvdread-$_libdvdread_version.tar.bz2"
    -DCROSSGUID_URL="$srcdir/crossguid-$_crossguid_version.tar.gz"
    -DFSTRCMP_URL="$srcdir/fstrcmp-$_fstrcmp_version.tar.gz"
    -DFLATBUFFERS_URL="$srcdir/flatbuffers-$_flatbuffers_version.tar.gz"
    -DFLATC_URL="$srcdir/flatbuffers-$_flatbuffers_version.tar.gz"
    -DUDFREAD_URL="$srcdir/libudfread-$_libudfread_version.tar.bz2"
  )

  echo "building kodi"
  cmake "${_args[@]}" ../"$_gitname"
  TMPDIR="$srcdir/tmp" make ${MAKEFLAGS}  
}

package() {
  _components=(
    'kodi'
    'kodi-bin'
    'kodi-eventclients-common'
    'kodi-eventclients-ps3'
    'kodi-eventclients-kodi-send'
    'kodi-tools-texturepacker'
    'kodi-addon-dev'
    'kodi-eventclients-dev'
  )

  echo "Installing Kodi"
  cd kodi-build
  for _cmp in ${_components[@]}; do
  DESTDIR="$pkgdir" /usr/bin/cmake \
    -DCMAKE_INSTALL_COMPONENT="$_cmp" \
     -P cmake_install.cmake
  done
}
