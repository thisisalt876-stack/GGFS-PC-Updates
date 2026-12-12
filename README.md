# GGFreakingSpotify for Windows: updates

This repository holds only the finished Windows builds of GGFreakingSpotify, published by its build
pipeline. It contains no source code. The app checks the newest release here and installs it from
Settings → Updates.

## What each release contains

- `GGFreakingSpotify-Windows.zip`: the app.
- `update.json`: a signed description of the release (version, file name, size and SHA-256 checksum).

The app installs a release only when:
- `update.json` is signed with the GGFreakingSpotify update key;
- the version is newer than the one you have;
- the download matches the signed size and checksum.

A published version is never replaced; every change gets a new version number.

## Installing by hand

1. Download `GGFreakingSpotify-Windows.zip` from the newest release.
2. Close the app and unzip the download over your current app folder. Your music, playlists and
   settings are kept, because they're stored separately.

If you're on version 3.8.0 or older, the app's own updater still finds the next version. You can
also install it by hand as above.
