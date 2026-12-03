# Heavy Duty (Native Android Media Downloader)

Heavy Duty is a native Android application built with **Kotlin**, **Jetpack Compose (Material 3)**, **Room**, **WorkManager**, **OkHttp**, and **AndroidX Media3 (ExoPlayer)**.

## Environment & Build Note

Google AI Studio runs inside a Linux/Node.js web container without the Android SDK, JDK, or Gradle daemon installed. Therefore, no pre-built `.apk` binary is generated inside this cloud container. All native Kotlin source files, Jetpack Compose screens, AndroidManifest intent filters, Gradle build scripts, resources, and automated tests are complete and ready to compile locally in Android Studio.

## Architecture Overview

- **Share Integration (`share/`, `MainActivity.kt`, `AndroidManifest.xml`)**: Registers `ACTION_SEND` (`text/plain`) and `ACTION_VIEW` (`http`/`https`) intent filters. `SharedTextUrlExtractor` parses single or multiple URLs from noisy share text and rejects empty, malformed, or private-network URLs.
- **Extensible Authorized Provider Layer (`provider/`)**:
  - `DirectMediaProvider`: Inspects direct `.mp4`, `.webm`, `.mp3`, `.m4a`, `.wav`, `.ogg`, `.flac`, `.aac` links via HTTP `HEAD`, verifying MIME type, content length, and `Accept-Ranges` support.
  - `InternetArchiveProvider`: Queries the official `https://archive.org/metadata/<id>` JSON API to expose real published variants and resolutions.
  - `WikimediaCommonsProvider`: Queries the official MediaWiki `imageinfo` API for open-license audio/video files.
  - `UnsupportedWebsiteFallbackProvider`: Never bypasses DRM, paywalls, or platform restrictions; explains why downloading is unavailable and lets the user open the original page in the In-App Browser.
- **Security (`security/UrlSecurityValidator.kt`)**: Blocks private IPv4/IPv6, loopback (`127.0.0.1`, `::1`), link-local (`169.254.0.0/16`), and `.local` hosts before connection and across HTTP redirect hops; rejects executable MIME types/extensions; sanitizes filenames; never auto-executes downloaded files.
- **Download Engine (`download/DownloadEngine.kt`, `MediaDownloadWorker.kt`)**: Runs reliable background transfers via WorkManager `ForegroundInfo` notifications, checks free disk space via `StatFs`, checks duplicate URLs, supports HTTP `Range` pause/resume only when the server returns `Accept-Ranges: bytes` / `206 Partial Content`, calculates live speed and ETA, and exports completed files via `MediaStore` or user-chosen Storage Access Framework (SAF) directory.
- **Persistence (`data/local/`)**: Room database v2 with explicit `Migration(1, 2)` covering `DownloadEntity`, `MediaFileEntity`, `DownloadHistoryEntity`, `PlaylistEntity`, `PlaylistTrackCrossRef`, `FavoriteEntity`, `BookmarkEntity`, `BrowserHistoryEntity`, and `AppSettingsEntity`.
- **Media3 Playback (`player/`)**: `ExoPlayer` video player (fullscreen, landscape toggle, speed, volume, PiP, resume position, subtitle toggle) and `MediaSessionService` background audio player with queue, shuffle, repeat, notification, and lock-screen controls.

## Opening & Building in Android Studio

1. Open the `/android` directory in **Android Studio Ladybug (2024.2)** or newer with **JDK 17** and **Android SDK API 35**.
2. Let Gradle sync using the included `gradle/libs.versions.toml` version catalog.
3. Run unit tests:
   ```bash
   ./gradlew testDebugUnitTest
   ```
4. Build a **Debug APK**:
   ```bash
   ./gradlew assembleDebug
   ```
   Output: `app/build/outputs/apk/debug/app-debug.apk`
5. Build a **Release APK** (configure your signing keystore in `app/build.gradle.kts` or Android Studio *Build -> Generate Signed Bundle / APK*):
   ```bash
   ./gradlew assembleRelease
   ```
   Output: `app/build/outputs/apk/release/app-release.apk`
