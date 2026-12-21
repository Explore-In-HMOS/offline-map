# Offline Map

Smart wearable (HarmonyOS watch) map demo built on Map Kit's `MapComponent`. The user pans and zooms the map, opens the "Offline Maps" menu, names the current view and downloads it as OpenStreetMap PNG tiles from the current zoom (13 or more) down to zoom 18; downloaded areas are listed, can be switched to with "Use" (rendered through a tile overlay read from app storage) or deleted. A location button centers the map on the watch's position with a marker, and downloads restart automatically when the default network changes. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one `@Entry` page with helper classes |
| SDK | HarmonyOS 6.0.0(20), target and compatible (`build-profile.json5`) |
| Kits | Map Kit (`MapComponent`, `map.TileOverlay`, markers), Network Kit (`@ohos.net.http`, `@ohos.net.connection`), Core File Kit (`@ohos.file.fs`), Location Kit (`@ohos.geoLocationManager`), Ability Kit (`@ohos.abilityAccessCtrl`), ArkUI (`@ohos.promptAction`) |
| Permissions | `ohos.permission.INTERNET`, `ohos.permission.GET_NETWORK_INFO`, `ohos.permission.LOCATION`, `ohos.permission.APPROXIMATELY_LOCATION` |
| Third-party packages | None |
| Tile source | `https://tile.openstreetmap.org/{z}/{x}/{y}.png` |
| Tested on | Huawei Watch 5 and the DevEco Studio emulator (README) |

## Layout

Sources are under `entry/src/main/ets/`.

| Path | Role |
|---|---|
| `pages/Index.ets` | `OfflineMapDemo`: map options (start at 31.98, 118.7, zoom 7), download limits (zoom 13-18, 4 parallel tiles, 15 s timeout, 20 KB per tile estimate), delete and switch logic |
| `pages/index/OfflineMapView.ets` | Overlay UI: menu, download button and progress, saved areas list, name and delete dialogs, location button |
| `pages/index/DownloadManager.ets` | Download job runner, progress, cancel, default-network listener that restarts the active job |
| `pages/index/TileOverlayManager.ets` | `tileProvider` that reads `<filesDir>/<area>/<z>/<x>/<y>.png` and returns an empty buffer when missing |
| `pages/index/ViewportTracker.ets` | Derives the visible zoom and tile range from requested tiles or the controller |
| `pages/index/LocationManager.ets` | Location permission request, location-enabled check, current location, marker |
| `pages/index/Types.ets` | Shared types and compatibility interfaces |
| `common/OpenStreetMapAPI.ets` | HTTP GET of one tile |
| `common/TileStorageHelper.ets` | `TileRange`, `TileDownloader`, writes tile files |
| `common/TileMathUtils.ets`, `common/OfflineMapUtils.ets` | Tile math and size estimate; folder listing, name sanitizing, recursive delete |

## Before it runs

- Map Kit needs an AppGallery Connect project with Map Kit enabled; the bundle name (`com.hmosdemos.wearable.offline_map` in `AppScope/app.json5`) must match the AGC app and the build must be signed with a profile from that project, or the map does not load.
- Location must be enabled on the watch, and the user must grant location permission for the location button.
- Downloads need internet on the watch.

## How offline areas work

- Each area is a folder `offline_map_<name>` under the app's `filesDir`; the default active area is `offline_map_default`.
- A download covers the visible tile range at the current zoom and every deeper level up to 18; the range doubles per level, so tile counts grow by about 4x per level. Keep the zoom limits or add a cap when changing them.
- Only the tile overlay reads local files; the Map Kit base map itself is not stored offline.
- OpenStreetMap's tile usage policy restricts bulk downloads and asks for an identifying `User-Agent` (currently `MyArkUIApp/1.0` in `OpenStreetMapAPI.ets`); use your own tile server for anything beyond a demo.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Map Kit only loads when the signature belongs to the AGC project that owns the bundle name (see Before it runs).
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`) or AGC files.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
