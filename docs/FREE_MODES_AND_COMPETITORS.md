# Free modes and competitive roadmap

## Product principles
All three modes are free and ad-free; no account, payment gate, proprietary service dependency for basic Home, root requirement, automatic task killing or destructive ADB commands. Preserve settings on mode changes. Do not claim speed improvements until profiled.

## Competitive benchmarks (2026-11-29)
| Competitor | Reference capability | Carpevion target |
|---|---|---|
| [Projectivy](https://play.google.com/store/apps/details?id=com.spocky.projengmenu) | Categories, layout, backgrounds, TV integration; some premium options | Free customization, safe input fallbacks |
| [FLauncher](https://gitlab.com/flauncher/flauncher) | Open-source ad-free app-first experience, categories, sideloaded apps | Lite mode, low footprint and offline-first operation |
| [ATV Launcher](https://atvlauncher.com/) | Custom app dashboard and widgets | Free folders, widget controls |
| [Dispatch](https://play.google.com/store/apps/details?id=com.spauldhaliwal.dispatch) | Plex-integrated content discovery | User-authorized local media and Plex/Jellyfin shortcuts |
| [AT4K](https://at4klauncher.com/) | Minimal Apple TV-style design | Large-screen focus and visual polish |
| [TIVI](https://tivilauncher.com/) | Feature-rich native TV dashboard | Advanced widgets, PIN and backups |
| [LTvLauncher](https://github.com/leanbitlab-org/LtvLauncher) | Lightweight network widget and ambient screensaver | OLED-friendly clock and network diagnostics |
| [Aerial TV Launcher](https://github.com/Gulianrdgd/aerial-tv-launcher) | Aerial screensaver, inputs, weather and Now Playing | Optional local video ambient mode |

This is a feature-oriented benchmark, not a measured popularity or performance ranking. Do not copy third-party assets/code without compatible licenses.

## Candidate implementation and remaining work
| Feature | Current branch status | Next gate |
|---|---|---|
| Lite/Pro/Ultra | Implemented preset logic and persistence; legacy balanced/premium migrate | Measure and test on low-RAM TV |
| App discovery/search | Implemented dual-intent discovery, adaptive columns, refresh, search | Test sideloaded apps, install/remove and remote keyboard |
| TV inputs | Detected passthrough inputs and best-effort VIEW URI | Xiaomi, Sony, TCL; OEM restrictions, cable and HDMI |
| Weather | City cache and hourly refresh; no fake forecast | Weather code, highs/lows, location disambiguation, provider terms |
| Media | Existing sessions, additional metadata/artwork fallbacks | Permission states, app-specific controls, callback lifecycle, progress |
| Wallpaper | Existing image picker, off-main sampled decode, daily palette | Reset, licensed daily images, storage/provider tests |
| Ambient | Existing moving clock DreamService | User-configured idle timeout, local photo/video, fallback |
| Layout | Scrollable header, adaptive app columns, immersive bars | Full focus, safe-area and resolution QA |
| Folders/categories | Planned | Create/edit/reorder, app pin/hide |
| Backup/restore, profiles/PIN | Planned | Versioned JSON, local file picker, privacy tests |
| Ultra blur/video/animations | Planned | GPU budget and reduced motion; graceful fallback |
| Media library/Watch Next | Planned | Local files and authorized provider APIs; no unauthorized OTT metadata |

## Proposed release sequence
1. 1.1.0-beta01: core upgrade, compile, emulator and physical remote QA. No production tag until verified.
2. 1.2: folders, ordering, search filters, JSON backup/restore, theme controls.
3. 1.3: richer media, real network type, weather forecast, input adapters and ambient photo/video.
4. 2.0: advanced glass effects and profiles, performance regression suite and supported-device matrix.

## Acceptance criteria
- Android 8+ baseline; 720p, 1080p and 4K display; 1 GB, 2 GB, 4 GB device tiers.
- All critical actions accessible using D-pad and OK/Back alone, with no focus traps.
- Verify Home selection/recovery without disabling stock Home.
- Confirm different HDMI ports actually switch or show honest unsupported state.
- Test app discovery after install/uninstall, city change offline/online, wallpaper permission, media permission denied/granted, idle resume, process death and reboot.
- Initial provisional PSS targets: Lite <= 90 MB, Pro <= 150 MB, Ultra <= 220 MB on representative devices; cold home startup target <= 2 s on baseline. Measure with adb shell dumpsys meminfo and startup tracing; not benchmarks yet.
- Run Gradle assembleDebug, lint, unit tests (add coverage) and real TV smoke tests before release.
- No ads or purchases; free API terms, attribution, licenses and release signing verified.

## Platform constraints
Android TV firmware determines Home key, HDMI/CEC, dream availability and content integrations. The launcher cannot clear other apps' data/caches, uninstall system bloatware or guarantee additional free RAM without privileged access. No promise of ad removal inside other apps.
