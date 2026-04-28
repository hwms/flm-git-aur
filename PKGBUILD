# Maintainer: GreyXor <greyxor@protonmail.com>
pkgname=fastflowlm-git
_basever=0.9.39
pkgver=${_basever}
pkgrel=1
pkgdesc="Run LLMs on AMD Ryzen AI NPUs in minutes. (git development version)"
arch=('x86_64')
url="https://github.com/hwms/FastFlowLM"
license=('MIT AND LicenseRef-FastFlowLMProprietaryBinaryLicenseAgreement-2.0')

depends=(
    'boost-libs'
    'curl'
    'ffmpeg'
    'fftw'
    'oniguruma'
    'readline'
    'xrt'
    'xrt-plugin-amdxdna'
)

makedepends=(
    'boost'
    'cmake'
    'git'
    'ninja'
    'rust'
)

source=(
    "${pkgname}::git+${url}.git"
    "fastflowlm@.service"
    "git+https://github.com/mlc-ai/tokenizers-cpp.git#commit=34885cf"
    "git+https://github.com/google/sentencepiece.git#commit=11051e3"
    "git+https://github.com/msgpack/msgpack-c.git#commit=092bc69"
)

b2sums=(
    'SKIP'
    '27177fa03b2343d5cabeb9121c7453aab8ac3a5124276efd519789671c29a3074a4d479acc60e569a4e71d9a003620c9bf320dcb67e3fb0bb9215c3999e72902'
    'SKIP'
    'SKIP'
    'SKIP'
)

pkgver() {
    cd "${srcdir}/${pkgname}"

    git describe --long --tags --match 'v*' --abbrev=7 2>/dev/null \
        | sed 's/^v//; s/-/.r/; s/-/./' \
        || printf "%s.r%s.g%s" "$_basever" "$(git rev-list --count HEAD)" "$(git rev-parse --short=7 HEAD)"
}

prepare() {
    cd "$srcdir/$pkgname"

    git submodule init
    git config submodule.third_party/tokenizers-cpp.url "$srcdir/tokenizers-cpp"
    git -c protocol.file.allow=always submodule update

    rm -rf "$srcdir/$pkgname/third_party/tokenizers-cpp/sentencepiece"
    cp -r "$srcdir/sentencepiece" "$srcdir/$pkgname/third_party/tokenizers-cpp/"

    rm -rf "$srcdir/$pkgname/third_party/tokenizers-cpp/msgpack"
    cp -r "$srcdir/msgpack-c" "$srcdir/$pkgname/third_party/tokenizers-cpp/msgpack"
}

build() {
    cd "$srcdir/$pkgname/src"

    cmake --preset linux-default
    cmake --build build
}

package() {
    cd "$srcdir/$pkgname/src"

    DESTDIR="$pkgdir" cmake --install build

    rm -f "$pkgdir/usr/local/bin/flm"
    rmdir --ignore-fail-on-non-empty "$pkgdir/usr/local/bin" "$pkgdir/usr/local" 2>/dev/null || true

    install -dm755 "$pkgdir/usr/bin"
    ln -s /opt/fastflowlm/bin/flm "$pkgdir/usr/bin/flm"

    install -Dm644 "$srcdir/fastflowlm@.service" \
        "$pkgdir/usr/lib/systemd/system/fastflowlm@.service"

    install -Dm644 "$srcdir/$pkgname/LICENSE_BINARY.txt" \
        "$pkgdir/usr/share/licenses/$pkgname/LICENSE_BINARY.txt"
    install -Dm644 "$srcdir/$pkgname/LICENSE_RUNTIME.txt" \
        "$pkgdir/usr/share/licenses/$pkgname/LICENSE_RUNTIME.txt"
    install -Dm644 "$srcdir/$pkgname/TERMS.md" \
        "$pkgdir/usr/share/licenses/$pkgname/TERMS.md"
}
