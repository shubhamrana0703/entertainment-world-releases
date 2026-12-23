# Entertainment World — Android Releases (Legacy Update Bridge)

Public release distribution repository preserved for existing **Entertainment World** Android installations. Binaries only — source code is private.

> **Latest TV migration release:** [v1.2.51-tv](https://github.com/shubhamrana0703/entertainment-world-releases/releases/latest) — upgrades existing Entertainment World Android TV installations in place to **MovieZon TV v1.2.51** (`versionCode 1251`, package ID `com.shubham.entertainmentworld.tv` unchanged).
> **Latest mobile release:** [v1.2.74](https://github.com/shubhamrana0703/entertainment-world-releases/releases/tag/v1.2.74) — Android Phone/Tablet **v1.2.74** (`versionCode 1274`, unchanged by the TV-only update).

## Downloads

- **Android TV (Leanback):** Download `EntertainmentWorld-TV-v1.2.51.apk` from the [Latest Release](https://github.com/shubhamrana0703/entertainment-world-releases/releases/latest), or update through the legacy app's **Settings → Check for Updates**.
  - This asset is the **same approved signed APK artifact** as `MovieZon-TV-v1.2.51.apk` in [`shubhamrana0703/moviezon-releases`](https://github.com/shubhamrana0703/moviezon-releases/releases/tag/v1.2.51-tv) (identical SHA-256 `a56094d807277b8125a81fa4d032a348a8010b06c1d30a3cd8f44bae3fa7bf4f`); only the legacy filename is different so old Entertainment World updaters can discover it.
- **Android Phone & Tablet:** Download `EntertainmentWorld-v1.2.74.apk` from the [v1.2.74 release](https://github.com/shubhamrana0703/entertainment-world-releases/releases/tag/v1.2.74).

## Auto-Update & Migration

- Legacy Entertainment World installations check the latest release automatically on launch and via **Settings → Check for Updates**.
- After installing MovieZon TV v1.2.51, subsequent update checks use the new **`shubhamrana0703/moviezon-releases`** release repository automatically, with this legacy repository retained as fallback.
- Package IDs (`com.shubham.entertainmentworld` / `com.shubham.entertainmentworld.tv`), signing certificate, sessions, My List, Continue Watching and preferences remain compatible across the in-place upgrade.
- `version.json` keeps the existing mobile channel at `v1.2.74` and updates only the TV channel to `v1.2.51` with cumulative release history.
- The updated v1.2.51 TV APK includes the enlarged 700x560 px (1400x1120 px at 4K, ~1.72x) neon TV + speakers splash logo with `image-rendering: high-quality` and rebalanced zero-overlap 1080p/4K spacing; phone/tablet splash sizing is unchanged.
- The Samsung Tizen TV WGT build is private and is never published in this repository.
