# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

**Statcast Compare** (Gradle project `MLBStatcastCompare`, package `com.folettary.statcastcompare`) is a phone-only, portrait-locked Android app. It compares MLB hitters and pitchers using Statcast data, and it also has team matchups, rankings, live game tracking, and bullpen views. It runs entirely on the device: there's no backend. It fetches public MLB data directly. It's distributed as a sideloaded APK, not through the Play Store.

## Build and run

There's no system Java on this Mac. Run Gradle from a terminal with Android Studio's bundled JDK:

```bash
export JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"
./gradlew :app:assembleDebug        # APK -> app/build/outputs/apk/debug/app-debug.apk
./gradlew :app:installDebug         # install on the running emulator / connected device
adb shell am start -n com.folettary.statcastcompare/.MainActivity
adb logcat --pid=$(adb shell pidof com.folettary.statcastcompare)   # app logs / crashes
```

- Gradle 9.6 wrapper, AGP 9.5.3. The Gradle daemon uses a JetBrains JDK 25 toolchain, provisioned through foojay.
- `compileSdk`/`targetSdk` 35, `minSdk` 24. The release build has R8 minify on (`app/proguard-rules.pro`).
- There are **no tests** and no lint setup beyond the default `./gradlew :app:lint`.
- **No dependencies:** no AndroidX (`android.useAndroidX=false`), no Kotlin. It uses only the plain Android framework, `org.json` and `HttpURLConnection`. Don't add libraries casually.
- CI: `.github/workflows/build-apk.yml` is a manual (`workflow_dispatch`) debug-APK build. It uses the Gradle wrapper and JDK 25 to match local builds, and uploads the `StatcastCompare-debug-apk` artifact.

## Architecture

**The entire app is one file:** `app/src/main/java/com/folettary/statcastcompare/MainActivity.java`, about 33.6k lines.

- **The UI is built entirely in code.** There are no layout XML files, no Fragments and no Compose. `buildUi()` builds a `ScrollView` → `root` `LinearLayout`, and every screen is rebuilt by clearing and re-adding views. Helpers like `text(...)`, `dp(...)` and `matchWrap()` are used everywhere. Custom graphics are inner `View` subclasses that draw on `Canvas` (`ComparisonBarView`, `StrikeZoneView`, `WinProbChartView`, `SparklineView`, `PremiumShareCardView`, and others).
- **Navigation:** four primary tabs, `TAB_HOME`, `TAB_MATCHUP`, `TAB_PROFILE` and `TAB_RANKINGS`, switched by `setPrimaryTab()`. Dialogs, inline selectors and "live focus mode" sit on top of these. `onBackPressed()` unwinds them in priority order.
- **Colors and typography:** colors are mutable instance fields (`NAVY`, `TEAL`, `INK`, `INK_SOFT`, `EYEBROW`, …) set in `initColors()`, and fonts are `tfRegular`/`tfMedium`/`tfBold`. Use these tokens rather than inline color literals. Team colors come from `TeamPalette`.
- **Threading:** several executors have deliberate roles. Use the matching one:
  - `io`: general data work.
  - `imgIo`: images only, newest request first, so the rows on screen load first.
  - `prewarmIo`: background headshot pre-caching.
  - `fanout`: a cached pool for nested parallel fetches inside one build, which avoids deadlocking the bounded pools.
  - `edgePool`: live-matchup "edge" previews.

  UI updates go through `main.post(...)` / `runOnUiThread`. Async screen renders check `nextScreenRequestToken()` / `isCurrentScreenRequest(token)` so results from a screen the user has left are thrown away.
- **Networking and caching:** all fetches go through `httpGet()` (around line 15940). It layers an in-memory `LruCache` (`textCache`), a disk cache in `cacheDir/http`, and stale-while-revalidate, using a per-URL TTL from `cacheTtlMs()`. A per-URL lock stops duplicate requests. `httpGetFresh()` skips the cache. More disk caches live in `cacheDir/img`, `season_stats` and `bullpen_apps`. Data sources:
  - `statsapi.mlb.com/api` for rosters, schedules, the live game feed and boxscores.
  - `baseballsavant.mlb.com` leaderboard CSVs for Statcast metrics. Savant can rate-limit requests or change its CSV format. When that happens, the app shows an error rather than bad data.
  - Images from `img.mlbstatic.com`, `midfield.mlbstatic.com` and `a.espncdn.com`.
- **Live games:** `LiveGame` / `LiveFeed` / `LiveAtBat` / `LivePitch` models are filled by polling. Polling starts and stops in `onResume`/`onPause` (`startLiveTrackerPolling`, `startSlatePolling`). Debug flags at the top of the class (`DEBUG_FORCE_LIVE`, `DEBUG_LIVE_HUD`, `DEBUG_TRACKING_WINDOW`) are for previewing live UI. Leave `DEBUG_FORCE_LIVE` and `DEBUG_LIVE_HUD` set to `false`.
- **Persistence:** `SharedPreferences` only, used for favorites (`PREFS_FAVORITES`), onboarding-seen and the tracking-window toggle. "Career" means Statcast-era career (2015 on, `STATCAST_START_YEAR`).
- **Data models** are plain static nested classes near the end of the file (`Player`, `Team`, `Stats`, `Metric`, `LeaderboardEntry`, `LiveGame`, …).

## Conventions

- **Version bumps:** each release raises `versionCode`/`versionName` in `app/build.gradle` (for example `470` / `'470.0.0'`). It also updates the `versionBadge` text in `buildUi()` (`"v470"`), which must stay in sync with the Gradle version.
- **Change comments:** comments are tagged with the version that introduced the change, for example `// v465: …`, and explain *why*. Follow this when changing behavior.
- **Navigating the file:** it's too large to read whole. Use grep (for example `grep -n "void render"`) and read the relevant ranges.
- **Git hygiene:** `.gitignore` covers `build/`, `.gradle/`, `local.properties` and the per-user `.idea/` files. The old `statcast-vNN-phone-fix.zip` backups were removed in v471; git history replaces them.
- **Default season:** use `latestSeason()`, not `Calendar.YEAR`. The calendar year only counts once its regular season has started (dates come from MLB's `/seasons` endpoint).
- **Season stats cache:** completed seasons are cached forever in `cacheDir/<SEASON_STATS_DIR>`. Bump `SEASON_STATS_DIR` whenever the stat math or what gets cached changes, or old values stay on devices.
- **Boxed doubles:** `cond ? someDouble : someNullableDouble` unboxes and throws on null. Cast the primitive branch to `(Double)`. This bug once truncated the MLB pitching leaderboard silently.
