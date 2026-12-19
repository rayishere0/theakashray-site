# bitpatch/ — static update files

Served at https://theakashray.com/bitpatch/ once merged to `main`
(Cloudflare Pages auto-deploys; nothing here is live until Ray merges).

## Files

- `manifest.json` — update manifest, the entry point:
  https://theakashray.com/bitpatch/manifest.json
  Schema: `version`, `pack{url,sha256,size}`,
  `apk{parts[] or url,sha256,size,package,versionCode}`,
  `minRetailVersion`, `notes`. Clients fetch this first and verify
  sha256 + size of anything they download.
- `bitpatch-data-1.0.zip` — BitPatch v1.0 **data files only**
  (15,846,443 bytes, sha256
  `0e79019da3fac2a050d1b073c7be61df221097aa25db6c4c96b3df02727a1e48`).
  Contents, paths preserved for extraction over the game folder:
  `config.qvm`, `LANGUAGE/{USA,english}/messages.res`,
  `MENUSYSTEM/{mainmenu,ingamemenu}.qvm`,
  `MENUSYSTEM/{menusystem,loadingscreen}.res`,
  `MENUSYSTEM/SOUND/sounds.res`,
  `MISSIONS/multiplayer/common/sounds/{sounds.qvm,sounds.res}`,
  `WEAPONS/weapon{,_base,_NoNades}.qvm` (13 files).
  Deliberately excluded: `BitPatch.dll`, `wsock32.dll`, the whole
  `dgVoodoo/` folder (Windows code the Android build never loads),
  plus `SCREENS/` intro images and the upstream txt docs.
- `index.html` — human-readable placeholder page explaining the above.

## Hosting limits (Cloudflare Pages)

- Max single asset: 25 MiB (26,214,400 bytes). The data pack
  (15.1 MiB) fits as one file.
- The IGI 2 APK (~39.7 MB) does **not** fit as one static file, so it
  is not committed here. `manifest.json` carries APK placeholders
  (`available: false`, part URLs reserved, hashes/sizes/versionCode
  null) plus the two honest options:
  1. Split-part: upload `igi2.apk.part1` / `igi2.apk.part2` (each
     under 25 MiB), clients concatenate in order and verify the
     whole-file sha256 before installing.
  2. R2: host the single APK on Cloudflare R2 (no 25 MiB asset cap)
     and point `apk.url` at it.
  Either way, fill in `apk.sha256`, `apk.size`, `apk.versionCode`
  (and per-part hashes/sizes if split) from the exact uploaded file
  in the same change that uploads it. Never publish a hash copied
  from a different build.

## Updating

New pack version: add the new zip under a new versioned filename
(never overwrite a published zip in place — clients cache by URL),
update `manifest.json` (`version`, `pack.url/sha256/size`, `updated`),
open a PR (short plain title, empty body), Ray merges, Pages deploys.
`/_headers` gives the manifest a short cache and versioned zips a
long immutable cache.
