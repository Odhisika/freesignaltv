# Push Notifications — Setup Guide

The app code is ready to receive push notifications. What's missing is the
Firebase project itself, which has to be created under your own Google
account — I can't do that step from here.

## What's already done in the project

- `@capacitor/push-notifications` is installed and synced into the Android
  project.
- The `POST_NOTIFICATIONS` permission (required on Android 13+) is added to
  the manifest.
- `index.html` requests notification permission and registers the device
  automatically when the app runs natively (this code does nothing on the
  plain website — it only activates inside the wrapped app).
- Tapping a notification that includes a `channelName` in its data payload
  will deep-link straight into that channel's player.
- The project's `build.gradle` already gracefully skips Firebase wiring if
  no config file is present, so **the app still builds and runs fine even
  before you finish this setup** — push notifications just won't fire until
  you complete the steps below.

## What you need to do

1. **Create a Firebase project** at console.firebase.google.com (free tier
   is enough).
2. **Add an Android app** to that project using the exact same package name
   as this project: `tv.signal.app`.
3. **Download `google-services.json`** from the Firebase console and place
   it at `android/app/google-services.json` in this project (same folder
   as `build.gradle` for the app module).
4. Rebuild in Android Studio — the google-services plugin will now activate
   automatically.
5. Run the app on a real device (FCM push doesn't reliably reach
   emulators) and grant the notification permission when prompted.
6. Check Android Studio's Logcat for a line like `Push registration
   token: ...` — copy that token, you'll need it to send yourself a test
   notification.

## Sending your first test notification

The fastest way to test, no code required:
- Firebase console → your project → **Engage → Messaging → New campaign
  → Notifications**.
- Write a title/body, target it to your app, and send. It should arrive on
  your device within a few seconds.

To make a notification deep-link into a specific channel, add a custom data
key when composing: `channelName` set to the exact channel name from
`channels.json` (e.g. `Bloomberg TV US`). Tapping the notification will open
that channel directly.

## Automating "breaking news" pushes later

Manual sends from the Firebase console work fine to start. When you're
ready to automate this (e.g. auto-notify when something newsworthy is
happening), the typical path is a small scheduled script that calls the
Firebase Admin SDK or FCM HTTP v1 API to send messages — this needs a
lightweight server or scheduled cloud function, not just static files.
Worth revisiting once you have a real signal for *what* should trigger a
notification (that's more of a content/editorial question than a technical
one at this stage).

---

# Multi-View — Code Review Notes (Android WebView)

I don't have an Android emulator in this environment, so I couldn't
literally click through the compiled app — the notes below come from a
close read of how the WebView engine (Chromium-based, same as Android
Chrome) handles this kind of code, plus fixes I made proactively. **Please
still hands-on test this yourself in Android Studio's emulator or a real
device before shipping** — this review lowers the odds of surprises, it
doesn't replace an actual test pass.

## What I found and fixed

- **Cramped tiles on phones**: the multi-view grid was fixed to a 2×2 layout
  regardless of screen size — fine on a tablet, cramped on a phone. Added a
  breakpoint so it stacks to a single column below 700px, giving each tile
  the full screen width.
- **CPU/decode load with 3–4 simultaneous streams**: this is the real risk
  on mid-range phones — decoding multiple concurrent HLS streams is
  meaningfully heavier than one. I added two mitigations: background
  (unfocused) tiles now request the *lowest available quality rendition*
  from each stream instead of the default/best one, and a small on-screen
  hint appears on narrow phones once 3+ tiles are active, suggesting the
  user remove one if things stutter.
- **Autoplay**: all multi-view tiles are muted by default, which is
  required for autoplay to work reliably in Chromium-based WebViews
  (unmuted autoplay without a direct user tap is blocked) — this was
  already handled correctly.

## What to specifically test by hand once you're in Android Studio

- Add all 4 tiles on a mid-range/low-end device profile in the emulator and
  watch for stutter or dropped frames — this is the scenario most likely to
  reveal a real problem.
- Confirm tapping a tile to "focus" it actually swaps audio correctly (only
  one tile audible at a time).
- Rotate the device — the layout should adapt, but this project doesn't
  yet lock or specially handle orientation changes during multi-view, so
  it's worth a look.
- Background the app mid-multi-view (press home, come back) — WebViews can
  sometimes drop video surfaces when backgrounded; confirm streams resume
  instead of showing a black tile.
