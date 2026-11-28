# Desktop Seasons: releases

Ready-built copies of Desktop Seasons, a macOS menu bar app where seasonal snow, petals, rain and leaves fall over the desktop and pile up on windows and the Dock.

This repository holds only the releases. The app checks the latest release's `manifest.json` to find updates.

**To install by hand**: download the newest `Desktop-Seasons-<version>.zip` from [Releases](../../releases/latest), unzip it, and move **Desktop Seasons** into your Applications folder. The app isn't signed with an Apple Developer account, so the first time you open it, go to **System Settings → Privacy & Security** and click **Open Anyway**. If macOS says the app "is damaged", run `xattr -cr "/Applications/Desktop Seasons.app"` in Terminal and open it again.

Needs macOS 14 (Sonoma) or later, Apple Silicon or Intel.
