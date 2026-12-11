# PASHXXX

PASHXXX is a branded build of the AnantPlay TV-first Android browser and native media-player project.

## Included websites

The first launch automatically adds these seven sites to Favorites:

- Pornhub — https://www.pornhub.com/
- XVideos — https://www.xvideos.com/
- xHamster — https://xhamster.com/
- XNXX — https://www.xnxx.com/
- RedTube — https://www.redtube.com/
- YouPorn — https://www.youporn.com/
- Tube8 — https://www.tube8.com/

The sites open inside the app's existing browser. Their own pages, age prompts, cookies, logins, and video playback remain controlled by each website. The app does not bypass age checks, logins, paywalls, DRM, regional restrictions, or other site controls.

## App capabilities

- Full in-app website browser with address bar, tabs/history and remote-friendly cursor.
- Existing native video-player handoff and playback controls where a site exposes a compatible stream.
- Existing pop-up/ad blocking, downloads, subtitles and casting features.
- Separate Android TV / Fire TV and Android phone builds.
- The seven websites are seeded into Favorites once on first launch. Users can remove or add favorites later.

## Build

Requirements: JDK 17+, Android SDK platform 34, Android build-tools 35.0.0, Go and Android NDK for the WARP helper.

```sh
warp/build.sh
./build.sh
```

GitHub Actions builds one universal artifact:

- `PASHXXX-Universal-v2.23.2.apk` — the same APK for Fire TV / Android TV and Android phones / tablets.

## Important

A successful APK build confirms compilation and package verification, not that every third-party website or video works on every network/device. Test the sites on the target Fire TV and phone. Availability, age confirmation and playback behavior are subject to each website and local law.

## Upstream

This repository is based on [AnantPlay](https://github.com/AnantPlay/android). See [THIRD_PARTY.md](THIRD_PARTY.md) and [LICENSE](LICENSE) for upstream and dependency notices.
