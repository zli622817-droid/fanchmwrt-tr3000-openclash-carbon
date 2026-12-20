# fanchmwrt-tr3000-openclash-carbon

GitHub Actions build of **FanchmWrt** (`fanchmwrt-25.12.6`) for **Cudy TR3000 256MB v1**
(`mediatek/filogic`, device `cudy_tr3000-256mb-v1`).

## Firmware composition

- **Base**: fanchmwrt/fanchmwrt branch `fanchmwrt-25.12.6`
- **OpenClash**: `luci-app-openclash` + runtime dependencies; mihomo core is downloaded
  online on first use (not bundled).
- **mentohust**: Ruijie authentication daemon + LuCI app, built from source
  (`zli622817-droid/openwrt-mentohust-apk`), baked into the rootfs.
- **Theme**: `luci-theme-carbon` (original source, default logo) set as default theme;
  the stock `luci-theme-fanchmwrt` is not installed. Bootstrap kept as fallback.
- **fwx suite**: fanchmwrt's own fwx netfilter module, daemon, shortcut-fe, legacy
  `iptables-mod-fullconenat`/`kmod-ipt-fullconenat`, nftables `kmod-nft-fullcone`
  and the fwx LuCI apps are retained.
- **fullconenat init fix**: the 2018 legacy xt extension defines a plain `void _init`,
  which collides with musl `crti.o` under the gcc 14 / binutils toolchain and fails at
  `.so` link with "multiple definition of `_init`". `patches/fullconenat/001-constructor-init.patch`
  rewrites it as a `__attribute__((constructor))` entry so the target self-registers
  when the extension `.so` is loaded.
- **LuCI speed patch**: `patches/01-luci-speed.patch` applied to `feeds/luci`
  (pinned luci `75a306d`). Adapted to this baseline: translation ETag/304 + batched
  write, lazy ubus/uci connect, atomic menu-index cache rename, deferred DHCP/first
  load panels, static-resource version query, uhttpd-mod-ucode collection dep.
  The upstream rpcd feature-probe cache and `/proc/stat` CPU sampling were dropped:
  this baseline's `getFeatures` builds the result object directly and exposes no
  `getCPUUsage` method, so those hunks do not port cleanly. If a future luci feed
  update drifts, re-check the patch context before applying.

## Build

Push a commit or run the `build-tr3000` workflow manually. Images land in the release
`build-<run>`:

- `sysupgrade.bin` (upgrade image)
- factory images (where the target layout provides them)

## Layout

```
.github/workflows/build.yml            # cloud build workflow
configs/tr3000.config                  # target + package selection fragment
files/etc/uci-defaults/                # Carbon default theme on first boot
patches/01-luci-speed.patch             # LuCI backend speed optimization
patches/fullconenat/001-constructor-init.patch
                                        # legacy xt extension init collision fix
```
