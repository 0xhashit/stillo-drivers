# Builds stillo-drivers from this checkout:  makepkg -f
# Each build gets a date-based version, so pacman -U always treats it as an upgrade.
pkgname=stillo-drivers
pkgver=0.1.0
pkgrel=1
pkgdesc='Stillo Drivers: finds the hardware, installs the drivers it needs and keeps them in step with every kernel (Settings > Drivers)'
arch=('x86_64')
url='https://stillo.org'
license=('Apache-2.0')
depends=(stillo python pacman pciutils usbutils polkit libnotify systemd)
makedepends=(meson ninja)
optdepends=(
  "mhwd: Manjaro's hardware database, used for graphics and network drivers on Manjaro"
  "nvidia-driver-assistant: NVIDIA's list of which driver suits each graphics card"
  'yay: drivers that only the AUR has, installed in a terminal'
)
backup=('etc/stillo/drivers.conf')
install=stillo-drivers.install
options=(!debug)

_tree="$(cd "$(dirname "${BASH_SOURCE[0]:-$0}")" 2>/dev/null && pwd)"
[[ -f "$_tree/meson.build" ]] || _tree="${startdir:-.}"

pkgver() {
  local base
  base=$(sed -n "s/^project('stillo-drivers', *'c', *version: *'\([^']*\)'.*/\1/p" "$_tree/meson.build")
  printf '%s.r%s' "${base:-0}" "$(date -u +%Y%m%d.%H%M%S)"
}

build() {
  meson setup "$srcdir/build" "$_tree" \
    --prefix /usr --libexecdir lib --sbindir bin \
    --buildtype plain --auto-features enabled --wrap-mode nodownload -D b_pie=true
  meson compile -C "$srcdir/build"
}

package() {
  meson install -C "$srcdir/build" --destdir "$pkgdir" --no-rebuild
  install -Dm644 "$_tree/NOTICE" "$pkgdir/usr/share/licenses/$pkgname/NOTICE"
}
