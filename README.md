# Carpevion TV Launcher

Free, ad-free Android TV / Google TV launcher from [Carpevion](https://github.com/Carpevion).

**Status:** Main contains Android source version 1.0.1 (build 2). This upgrade branch contains a 1.1.0-beta01 candidate (build 3). Compilation and physical TV QA are release gates, not claimed results.

## Free modes
- **Lite:** Solid cards, no built-in mountain artwork, compact clock, reduced home widgets and focus effects. App launching, input shortcuts and local wallpapers remain available.
- **Pro:** Translucent cards, configurable home widgets, media and daily palette rotation.
- **Ultra:** Pro functions with richer visual styling, focus scaling and shadows. True blur and animated/video backgrounds are future work.

All modes are local settings, not paid tiers. No ads, purchases, subscriptions or account required by the launcher. Third-party streaming apps keep their own terms.

## Current candidate
- TV and standard launchable activities, favorites, search, responsive app-grid columns, manual and lifecycle/package refresh.
- Clock/date, local calendar, connectivity indicator, city-based weather with city-keyed cache and hourly refresh.
- System document-picker wallpaper with bounded sampled decoding and off-main-thread I/O; daily palette rotation.
- Detected passthrough TV inputs and best-effort source switching, live TV app shortcut, file-picker and cast settings shortcuts.
- Media app shortcuts, active MediaSession metadata/artwork and media keys where supported.
- Row arrangement, mode selection, widget visibility, ambient DreamService clock.
- Immersive display request, Back navigation, scrollable navigation header.

## Build
Android SDK 35, JDK 17, Kotlin/Compose, minSdk 26 (Android 8).
```bash
gradle :app:assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```
Use the existing GitHub Actions workflow to compile the debug APK. Do not disable the stock launcher; default Home, HDMI, cast, and screensaver availability vary by manufacturer.

## Documentation
- [Upgrade specification, competitors and release gates](docs/FREE_MODES_AND_COMPETITORS.md)
- [Original roadmap](ROADMAP.md) (historical plan; not an implementation status tracker)

Weather data: [Open-Meteo](https://open-meteo.com/) (attribution required; free hosted endpoint is subject to non-commercial terms and quotas). The app must remain usable offline. MIT was planned; verify/add an actual LICENSE and third-party notices before public source distribution.

No APK release is implied by this branch. See GitHub Actions for build status.
