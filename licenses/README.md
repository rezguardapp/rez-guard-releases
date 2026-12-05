# REZ GUARD — license and notice files

This folder contains the third-party license texts and the generated npm inventory that
ship with REZ GUARD 2.18.0. The REZ GUARD End User License Agreement is not in this
folder; it is the root `LICENSE.txt` file (and is displayed by the installer and the
portable first-run gate).

| File | What it covers | Fixed SHA-256 |
|---|---|---|
| `GPL-3.0.txt` | GNU General Public License version 3 | `3972dc9744f6499f0f9b2dbf76696f2ae7ad8af9b23dde66d6af86c9dfb36986` |
| `sing-box-LICENSE.txt` | sing-box copyright, GPL notice and additional name-use clause | `650d5e3b99a446fb38e820fa87a49562e0c79eab868fff58618ac487a58e554c` |
| `wintun-prebuilt-license.txt` | WireGuard LLC Wintun Prebuilt Binaries License | `183adac21e7d96c508c8fd34d394b7b6708bc81564ad1bad61ab66143a008cd2` |
| `npm-packages.txt` | production npm package inventory (generated) | checked by `scripts/verify-licenses.mjs` |

## Two different licenses

- **REZ GUARD itself** is proprietary freeware. Its EULA is `../LICENSE.txt`. It is not
  MIT and it is not an open-source license. It permits free personal use on devices you
  own or control and prohibits redistribution, resale, renaming and modified builds
  without written permission.
- **Third-party components** keep their own licenses. Those licenses govern only the
  third-party component and do not grant rights to the REZ GUARD source code, name,
  logo, user interface or other proprietary materials.

## sing-box 1.14.6

The shipped `sing-box.exe` is the unmodified official Windows amd64 build. Its SHA-256 is
`fc8ccbf26ea9d351ec3d7484e6420427513aca2b3d9520b5d68f23efa2f7d419`. The upstream
project is at https://github.com/SagerNet/sing-box and the exact corresponding source
tag is https://github.com/SagerNet/sing-box/tree/v1.14.6. The full GPL text is in
`GPL-3.0.txt`.

The owner must confirm the final GPL source-offer method with a lawyer before public
release. The current prepared method is the official source tag and archive link above,
with the archive SHA-256 recorded in `../THIRD-PARTY-NOTICES.txt`.

## Wintun 0.14.1

The shipped `wintun.dll` is the unmodified official 0.14.1 amd64 DLL. Its SHA-256 is
`e5da8447dc2c320edc0fc52fa01885c103de8c118481f683643cacc3220dafce`. REZ GUARD uses it
through the documented Wintun API (via sing-box) and keeps the license text and notices
with the distributed DLL.

## Regenerating the npm inventory

After a dependency change, run:

```bash
npm run licenses:inventory
npm run licenses:verify
```

`licenses/npm-packages.txt` is generated from `package-lock.json`; `licenses:verify`
fails the build if the inventory is stale, a production package lacks a declared
license, or the pinned license texts change.
