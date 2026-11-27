# Maintainer: Shadichy <shadichy@blisslabs.org>

pkgname=cros-bootstat
pkgver=0.0.2
pkgrel=1
pkgdesc='Chrome OS Boot Time Statistics Utilities and Library'
arch=('x86_64')
url='https://chromium.googlesource.com/chromiumos/platform2/+/HEAD/bootstat'
license=('BSD-3-Clause')
depends=(
  'cros-libbrillo'
  'cros-libchrome'
  'cros-rootdev'
  'gcc-libs'
  'glibc'
)
makedepends=(
  'clang'
  'compiler-rt'
  'cros-common-mk'
  'git'
  'gn'
  'lld'
  'llvm'
  'ninja'
  'pkgconf'
  'python'
)
options=('!lto')

_local_src_dir=""

_resolve_local_src() {
  _local_src_dir=""
  local base=""
  [[ -n "${CROS_LOCAL_SRC:-}" ]] || return 0
  base="$(cd "${startdir:-$PWD}" && cd "${CROS_LOCAL_SRC}" 2>/dev/null && pwd)" || return 0
  [[ -d "${base}/tree/src/platform2/bootstat" ]] && _local_src_dir="${base}/tree/src/platform2"
  [[ -z "${_local_src_dir}" && -d "${base}/src/platform2/bootstat" ]] && _local_src_dir="${base}/src/platform2"
  [[ -z "${_local_src_dir}" && -d "${base}/platform2/bootstat" ]] && _local_src_dir="${base}/platform2"
  return 0
}

_resolve_local_src
if [[ -n "${_local_src_dir}" ]]; then
  source=()
  sha256sums=()
else
  source=(
    'platform2::git+https://chromium.googlesource.com/chromiumos/platform2.git#branch=main'
  )
  sha256sums=(
    'SKIP'
  )
fi

prepare() {
  local src_dir="${srcdir}/platform2"

  _resolve_local_src
  [[ -z "${_local_src_dir}" ]] || src_dir="${_local_src_dir}"

  rm -rf "${srcdir}/work" "${srcdir}/out"
  mkdir -p "${srcdir}/work" "${srcdir}/out"

  install -Dm644 "${src_dir}/LICENSE" "${srcdir}/work/LICENSE"
  tar -C "${src_dir}/bootstat" \
    --exclude='./.git' \
    --exclude='__pycache__' \
    --exclude='*.pyc' \
    --exclude='*.pyo' \
    -cf - . | tar -C "${srcdir}/work" -xf -
}

build() {
  cd "${srcdir}/work"
  export CC=clang
  export CXX=clang++
  export AR=llvm-ar
  export PKG_CONFIG_IGNORE_CONFLICTS=1

  platform2-arch-build \
    --pkg bootstat \
    --src "${srcdir}/work" \
    --out "${srcdir}/out" \
    --libdir /usr/lib \
    --action configure

  ninja -C "${srcdir}/out/out/Default"
}

package() {
  install -Dm755 "${srcdir}/out/out/Default/lib/libbootstat.so" "${pkgdir}/usr/lib/libbootstat.so"
  install -Dm755 "${srcdir}/out/out/Default/bootstat" "${pkgdir}/usr/bin/bootstat"
  install -Dm755 "${srcdir}/work/bootstat_summary" "${pkgdir}/usr/bin/bootstat_summary"
  install -Dm755 "${srcdir}/work/bootstat_archive" "${pkgdir}/usr/bin/bootstat_archive"
  install -Dm755 "${srcdir}/work/bootstat_get_last" "${pkgdir}/usr/bin/bootstat_get_last"
  install -Dm644 "${srcdir}/work/bootstat.h" "${pkgdir}/usr/include/metrics/bootstat.h"
  install -Dm644 "${srcdir}/work/tmpfiles.d/bootstat.conf" "${pkgdir}/usr/lib/tmpfiles.d/bootstat.conf"
  install -Dm644 "${srcdir}/work/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
