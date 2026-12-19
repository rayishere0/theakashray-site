# bitpatch/ — static update files

Served at https://theakashray.com/bitpatch/ once merged to `main`
(Cloudflare Pages auto-deploys; nothing here is live until Ray merges).

## Files

- `manifest.json` — update manifest, the entry point:
  https://theakashray.com/bitpatch/manifest.json
  Schema 1 (the schema the retail app's loader parses):
  `apk{package,versionCode,url,sha256,size}`,
  `data{version,url,sha256,size,files[]}`. Clients fetch this first
  and verify sha256 + size of anything they download.
- `bitpatch-data-1.0.0.zip` — canonical BitPatch v1.0.0 data pack,
  built by `tools/bitpatch_pack.py` on Ray's PC (16,129,107 bytes,
  sha256 `71e6a03759eff77eccdd4005105976b9a65e66141fcf4944899e607b5572490d`,
  18 overlay files incl. `SCREENS/intro/` images and the upstream
  README/mp-changes docs). Excluded: `BitPatch.dll`, `wsock32.dll`,
  the whole `dgVoodoo/` folder (Windows code the Android build
  never loads).

## APK hosting (Cloudflare R2)

The BitPatch APK (39,611,033 bytes) exceeds the Cloudflare Pages
25 MiB single-asset limit, so it is hosted on R2 instead:
`https://downloads.theakashray.com/bitpatch/igi2-bitpatch-signed.apk`
(bucket custom domain `downloads.theakashray.com`). The manifest
`apk.url` points there; `apk.sha256`/`size`/`versionCode` must
always describe the exact file uploaded to R2. Upload the APK to R2
BEFORE merging a manifest that references it, or clients will get a
404. Never overwrite a published APK object in place for a new
version — upload under a versioned key and update the manifest.

## Updating

Data-only update: build the new pack with `tools/bitpatch_pack.py`,
add the zip under a new versioned filename (never overwrite a
published zip in place — clients cache by URL), update
`manifest.json` data fields, open a PR (short plain title, empty
body), Ray merges, Pages deploys. No APK replacement needed.

Engine update: build/sign the APK with the same key, bump
versionCode, upload to R2 under a versioned key, update manifest
`apk` fields in the same PR. `/_headers` gives the manifest a short
cache and versioned zips a long immutable cache.
