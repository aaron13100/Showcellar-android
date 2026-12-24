# Showcellar for Android

Showcellar for Android plays the movies and shows on your own [Showcellar](https://aaron13100.github.io/Showcellar/) media server on an Android phone or tablet.

It is an independent fork of [Jellyfin for Android](https://github.com/jellyfin/jellyfin-android). It is not affiliated with, endorsed by, or supported by the Jellyfin project.

## What it does

- **Browse and play your library.** The app opens your server's web client, so you see the same library and watch progress as in a browser.
- **Choose the video player.** Use the web player, the app's integrated player, or an external app such as VLC or mpv.
- **Download movies and episodes to watch offline.** This works for MP4 files with H.264 video and AAC audio. The app marks other formats as not available offline.

The app contains no movies or shows. You add your own to the server.

## Connect to your server

1. Start your Showcellar server and connect the Android device to the same network.
2. Open the app. Enter the server's address, such as `http://server-address:8096`, and tap **Connect**. You can also tap **Choose server** to pick one the app found on your network.
3. Sign in with your account on that server.

Connecting from outside your home needs additional network setup on the server's side.

The server's source code is in [Showcellar-server](https://github.com/aaron13100/Showcellar-server), and the web client's is in [Showcellar](https://github.com/aaron13100/Showcellar).

## Build it from this repository

This repository has no ready-made app to download. To build one, you need JDK 21 and the Android SDK, platform 36. The app runs on Android 5.0 or later.

```sh
git clone https://github.com/aaron13100/Showcellar-android.git
cd Showcellar-android
./gradlew assembleLibreDebug
```

The APK is written under `app/build/outputs/apk/libre/debug/`. To build and install it on a connected device or emulator, run `./gradlew installLibreDebug`. You can also open the project in Android Studio and run it from there.

There are two variants:

- **libre** has no Google Cast support.
- **proprietary** adds Google Cast support, using Google's Cast libraries. Build it with `./gradlew assembleProprietaryDebug`.

Showcellar was called SlopTank until December 2026. Some internal names still use that name, and an app built from this branch still shows the name Jellyfin on the device.

## Licence and credit

This source is distributed under the GNU General Public License, version 2. See [LICENSE.md](LICENSE.md). Showcellar for Android builds on the work of the Jellyfin project and its contributors, and their copyright and licence notices stay in the source.

The integrated player uses Jellyfin's [FFmpeg decoder for AndroidX Media](https://github.com/jellyfin/jellyfin-androidx-media), which has its own licences.
