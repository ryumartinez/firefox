# Updating the rotation-lock Fenix fork

The patch is one commit (plus this UPDATE.md in a second commit) on branch `fullscreen-respect-rotation-lock`, on top of
Mozilla's `release` branch (https://github.com/mozilla-firefox/firefox).
`mozconfig` (git-ignored) targets aarch64 in artifact mode, objdir `objdir-android-aarch64`.

## 1. Pull the new Firefox release

```sh
cd ~/AAGitRepos/firefox
git fetch --depth 200 origin release
git log -1 --format=%s origin/release      # check the new version
cat browser/config/version.txt             # current version, for comparison
```

## 2. Move the patch onto it

The clone is shallow, so replay just our two commits (patch + UPDATE.md) instead of relying on a merge base:

```sh
git switch fullscreen-respect-rotation-lock
git rebase --onto origin/release HEAD~2
```

If it conflicts, open
`mobile/android/android-components/components/feature/media/src/main/java/mozilla/components/feature/media/fullscreen/MediaSessionFullscreenFeature.kt`
and re-apply the idea: the landscape (`portrait == false`, not in PiP) branch must use
`ActivityInfo.SCREEN_ORIENTATION_USER` instead of `SCREEN_ORIENTATION_SENSOR_LANDSCAPE`.
Fix the matching assertion in `MediaSessionFullscreenFeatureTest.kt`, then `git rebase --continue`.
If upstream fixed bug 1992382 themselves, drop the commit (`git rebase --skip`).

Back up the rebased branch to the GitHub fork (`fork` remote, https://github.com/ryumartinez/firefox).
The rebase rewrote history, so a plain push is rejected; use:

```sh
git push --force-with-lease fork fullscreen-respect-rotation-lock
```

`--force-with-lease` only overwrites the fork if it still holds what you last pushed.

Optionally trim old history afterwards: `git reflog expire --expire=now --all && git gc --prune=now`.

## 3. Rebuild

```sh
export PATH=$HOME/.mozbuild/bin:$PATH
./mach bootstrap --no-interactive --application-choice "GeckoView/Firefox for Android Artifact Mode"   # only if mach asks for it / toolchains changed
./mach build                              # downloads matching prebuilt Gecko, ~5 min
./mach gradle fenix:assembleNightly       # ~8 min
./mach gradle :components:feature-media:testDebugUnitTest --tests 'mozilla.components.feature.media.fullscreen.*'
```

If the build fails in strange ways after a version jump, run `./mach clobber` and rebuild.
`bootstrap` writes a new `mozconfig` only when none exists; if it overwrites it, re-add
`ac_add_options --target=aarch64-linux-android` and `mk_add_options MOZ_OBJDIR=./objdir-android-aarch64`.

## 4. Install

```sh
adb install -r objdir-android-aarch64/gradle/build/mobile/android/fenix/app/outputs/apk/nightly/fenix-arm64-v8a-nightly.apk
```

`-r` updates in place and keeps your profile (and uBlock Origin). This only works while the APK is
signed by the same key: `~/.android/debug.keystore`. **Back that file up.** If it's lost, you'll
have to uninstall (losing app data) before installing a build signed with a new key.
