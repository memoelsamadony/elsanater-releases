# ECMS — elsanater releases

Public distribution point for the **ECMS elsanater** Android app.

This repository hosts only the release **APK** files. The application source
code lives in a separate, private repository. The app's built-in updater polls
this repo's *latest release* and offers users a one-tap in-app update.

## How releases work

The in-app updater calls the GitHub API for the latest release of this repo and
compares its tag against the installed version:

- **Tag** — a semantic version, e.g. `v1.0.1` (a leading `v` is optional).
  The app updates only when the tag is **newer** than the installed version.
- **APK asset** — attach exactly one `.apk` file to the release. The updater
  downloads the first asset whose name ends in `.apk`.
- **Release notes** — the release description (body) is shown to users inside
  the update sheet.
- **Forced update** — append `+force` to the tag (e.g. `v1.1.0+force`) to make
  the update non-dismissible.

## Publishing a new version

1. Bump `version:` in the app's `pubspec.yaml` (e.g. `1.0.1+2`).
2. Build the release APK: `flutter build apk --release`.
3. Create a GitHub release here with a matching tag and attach the APK:

   ```sh
   gh release create v1.0.1 path/to/app-release.apk \
     --repo memoelsamadony/elsanater-releases \
     --title "v1.0.1" \
     --notes "What changed in this version."
   ```

> **Signing note:** every APK published here must be signed with the **same**
> key as the previously installed build. Android refuses to install an update
> whose signature does not match the installed app.
