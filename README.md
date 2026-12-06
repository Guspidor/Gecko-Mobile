# Gecko Mobile

Gecko for Android phones: the same catalogue, sources, player and settings as
[Gecko for Windows](https://github.com/Guspidor/Gecko), in a touch-friendly
layout. Peer-to-peer (Torrentio) is Windows-only.

## Install

1. Download the latest `Gecko-Mobile-*.apk` from [Releases](https://github.com/Guspidor/Gecko-Mobile/releases).
2. Allow installation from unknown sources for your browser or file manager.
3. Install and open Gecko. Android 6.0+ with an up-to-date WebView.

The APK is signed with the Gecko release key; installing a newer version keeps
profiles, lists and settings.

## Same engine, same pages

The Rust engine (catalogues, source ranking, video relay, subtitles, live TV,
downloads) runs inside the app and serves the interface locally. Windows,
mobile and TV share the same `assets/` pages: a feature or a design change made
once ships to all three, each with its own layout and input model.

## Updates

This repository is the update channel for the phone version. Settings → About
reads the latest release here; publishing a mobile version does not affect the
TV or Windows builds.

## Build

See the `README.md` of the desktop repository: `outils/plateformes.ps1` builds
both Android apps from the shared core.
