# RAHMAN TV — Android App

RAHMAN TV is a live TV streaming app for Android: 300+ live channels, live
sports events, movies and Bangla dramas in a YouTube-style interface.

> **Latest release: v2.2.6** (versionCode 9) — fixes the broken in-app update:
> the live channel list is now parsed correctly, channels auto-refresh, and
> the app checks the live `version.json` for new APKs. Install v2.2.6 once
> manually; from v2.2.6 on, channel and APK updates are detected automatically.

## Features

- **Live TV** — 300+ channels (Bangla, sports, news, entertainment, kids and
  more), fetched live from the BDStreamHub admin panel, so new channels and
  live events appear without reinstalling the app
- **Live Events** — currently running matches shown at the top of the feed
- **Multi-server** — channels with more than one source show Server 1 / 2 / …
  buttons beside the player. If one server fails, switch to the next; a failed
  server is marked and the app offers the next server automatically
- **Movies** — public-domain films from Internet Archive (verified direct links)
- **Natok** — Bangla dramas from official YouTube channels (embedded player)
- **Player** — auto-detects the stream format: m3u8 (HLS), mpd (DASH),
  mp4 / mkv / webm (native); fullscreen with immersive mode
- **YouTube-style layout** — full-width player, single-column large-card feed,
  three-dot menu on each card, exact 16:9 player lock
- **Live channel updates** — a visible refresh button reloads the channel list
  from the admin panel at any time; the list is also re-fetched automatically
- **In-app update check** — the app compares its version against the live
  `version.json` and shows an update banner with a download link when a newer
  APK is available

## How it works

The app is a Kotlin WebView wrapper around the RAHMAN TV web app
(`app/src/main/assets/rahman-tv.html`, bundled web-app version 2.3). The web
app fetches the channel list live at runtime from the admin panel's
`channels.json`:

```
https://raw.githubusercontent.com/tunnabri-ops/bdstreamhub-admin/main/channels.json
```

So the channel list and live events stay fresh while the app shell ships
inside the APK. The same file powers the update check:

```
https://raw.githubusercontent.com/tunnabri-ops/rahman-tv-android/main/version.json
```

`version.json` holds the latest version and the APK download URL. When it
reports a newer version, the app shows an update banner and a download link —
no reinstall hunting required.

Channels are grouped by name: entries with the same name but different URLs
are kept as separate servers for that channel (dedupe is by URL only, never
by name), so a dead server removes only that entry, never the whole channel.

## Install

1. Download the APK from the latest GitHub Actions run
   (**RahmanTV-Android** artifact), or from the `apk_url` in
   [`version.json`](version.json).
2. Open the APK on your phone and allow **"Install unknown apps"** once.
3. Android 7.0+ (API 24) required.

## Build it yourself

Push to `main` and GitHub Actions builds a debug APK automatically
(`.github/workflows/build-apk.yml`, artifact name `RahmanTV-Android`), or
build locally:

```sh
gradle assembleDebug
# APK: app/build/outputs/apk/debug/app-debug.apk
```

Requires JDK 17 and the Android SDK (API 34, build-tools 34.0.0).
Gradle 8.7 is used by CI.

### Project layout

| Path | What it is |
| --- | --- |
| `app/src/main/java/com/rahman/tv/MainActivity.kt` | Kotlin WebView shell (fullscreen video, back-button handling, external links open in the browser) |
| `app/src/main/assets/rahman-tv.html` | The bundled RAHMAN TV web app (feed, player, multi-server, update check) |
| `app/src/main/AndroidManifest.xml` | App id `com.rahman.tv`, Internet permission, launcher activity |
| `app/build.gradle` | `minSdk 24`, `targetSdk 34`, `versionCode` / `versionName` |
| `version.json` | Latest version + APK download URL, read live by the app |
| `.github/workflows/build-apk.yml` | CI: JDK 17, Gradle 8.7, `assembleDebug`, uploads the APK artifact |

### Tech details

- **Language:** Kotlin (WebView wrapper) + HTML/CSS/JavaScript (web app)
- **App id:** `com.rahman.tv`
- **minSdk:** 24 (Android 7.0) · **targetSdk / compileSdk:** 34
- **Permissions:** `INTERNET`, `ACCESS_NETWORK_STATE` only

## Version history

| Version | versionCode | Notes |
| --- | --- | --- |
| **2.2.6** | 9 | **Latest.** Fixes the broken in-app update: live `channels.json` array parsing, auto-refresh of the channel list, and a live `version.json` APK check with update banner. Install this version once manually; later updates are detected automatically. |
| 2.2.5 | — | Reverted to the full-width player, single-column large-card feed and three-dot button (the smaller mobile player / 2-column feed in v2.2.1 was rejected as less user-friendly). |
| 2.2.1 | — | Smaller mobile player and 2-column feed (later reverted in v2.2.5). |

> Older version history is not recorded in the repo; the table above covers
> what is verified from the project files and release notes.

## Channel sources

Channels are managed in the BDStreamHub admin panel
([`tunnabri-ops/bdstreamhub-admin`](https://github.com/tunnabri-ops/bdstreamhub-admin))
and published as `channels.json`. The app never hard-codes a channel list —
everything comes from that live file, so adding a channel in the admin panel
makes it appear in the app after a refresh.

## Contributing

Issues and pull requests are welcome. Please keep changes focused: the app
is a thin WebView shell, so most behaviour lives in `rahman-tv.html`.
If you change the version, bump `versionName`/`versionCode` in
`app/build.gradle`, `APK_VERSION` in `rahman-tv.html`, and `version.json`
together.

## License

MIT — see [LICENSE](LICENSE).
