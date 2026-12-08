# NumberClock (Version 1 starter)

An Android Kotlin + Jetpack Compose starter project for up to 20 independent number counters.

## Current prototype features
- Up to 20 counters
- Custom current/starting number, increase amount, interval
- Optional target number
- Optional stop-after duration
- Start/pause/stop, edit, delete
- Locally saved counter state and history
- Timestamp-based catch-up when the app is reopened
- GitHub Actions workflow to build a debug APK

## Important prototype notes
- This is a starter build, not a release-ready app.
- The current stop-time field is a duration in minutes from when the counter is created/edited, not a wall-clock time-of-day.
- History keeps detailed entries for recent catch-up intervals and summarizes older missed intervals.
- The prototype uses the phone's wall-clock timestamp. Changing the device clock can affect elapsed-time calculations; a later hardening pass should add reboot/time-change handling and tests.
- Android may delay background work/notifications. The displayed count is recalculated when the app opens and while it is visible; this prototype does not promise exact background notifications.
- The initial app currently starts with zero counters; add your seven counters manually. A later iteration can add a seven-counter setup/import screen.
- Test on a device before relying on the values.

## Build
The GitHub Actions workflow builds `app-debug.apk` when pushed to `main` or manually run from the Actions tab.
