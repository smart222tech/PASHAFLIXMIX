# PASHXXX

A minimal Android / Android TV / Fire TV browser-to-player app based on the working Kellerkino Edition.

## Built-in websites

The first launch keeps Kellerkino and adds these seven sites to the home screen automatically:

- Kellerkino — https://kellerkino.com
- Pornhub — https://www.pornhub.com/
- XVideos — https://www.xvideos.com/
- xHamster — https://xhamster.com/
- XNXX — https://www.xnxx.com/
- RedTube — https://www.redtube.com/
- YouPorn — https://www.youporn.com/
- Tube8 — https://www.tube8.com/

Existing saved websites are preserved. Users can still add and remove websites manually.

## App capabilities

- Existing embedded WebView browser with the upstream ad and pop-up blocking implementation.
- TV remote pointer / air-mouse navigation and touchscreen support.
- Automatic stream detection and hand-off to the built-in native Media3 video player.
- Full-screen playback.
- One universal APK for Android phones, Android TV and Fire TV; the app selects phone or TV layout based on the device.

The seven new websites and Kellerkino are opened as normal websites inside the existing browser. Their own cookies, age prompts, logins, and playback rules remain controlled by the websites. The app does not bypass age checks, logins, paywalls, DRM, regional restrictions, or other site controls.

## Build

GitHub Actions builds one artifact:

- `PASHXXX-Universal-v2.23.3.apk` — universal APK for Android phones and Android TV / Fire TV.

The universal APK includes ARM64 (`arm64-v8a`) and ARMv7 (`armeabi-v7a`) native libraries.

After a successful run, download the `PASHXXX-universal-apk` artifact from the run's **Artifacts** section.

The build uses Android SDK platform 34, JDK 17 and the included WARP helper build required by retained upstream networking classes.

## Notes

A successful build verifies compilation, package structure, native ABIs and APK signature. It does not by itself prove that every third-party website or video works on every network or device.

Users are responsible for the websites they choose to visit and for complying with applicable law and each site's terms.

## Upstream

Based on the AnantPlay Android project. See the upstream repository and its license for third-party notices and component attribution.
