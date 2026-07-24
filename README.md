# Signal

A free, single-page live TV channel guide. Browse channels by category, search by name, and stream live HLS feeds directly from each broadcaster's official servers — nothing is hosted or re-encoded.

## Features

- **Live HLS streaming** — plays m3u8 streams in-browser via hls.js (native HLS on Safari/iOS)
- **Multi-View** — watch up to 4 channels side by side; tap a tile to focus it and hear its audio
- **Chromecast** — cast any channel to a TV using the Google Cast SDK
- **Favorites** — star any channel to pin it to a dedicated tab (stored in localStorage)
- **Continue Watching** — resumption banner picks up where you left off
- **Search & Filter** — real-time search plus category tabs (World News, Business & Finance, etc.)
- **Push Notifications** — deep-link support via Capacitor (Android native app only; see below)
- **Responsive** — mobile-first layout, dark theme

## Deployment

The app is a single `index.html` file with no build step. Host it on any static server (GitHub Pages, Netlify, etc.) or just open the file directly in a browser.

```
# quick local preview
python3 -m http.server 8000
# then open http://localhost:8000
```

## Android (Capacitor) Build

The project can be wrapped as a native Android app with [Capacitor](https://capacitorjs.com). The HTML/JS works as-is inside a WebView.

1. `npm install` (installs Capacitor dependencies)
2. `npx cap add android` (if not already added)
3. `npx cap sync`
4. Open `android/` in Android Studio and build

### Push Notifications

Push notifications are wired up via `@capacitor/push-notifications` but require a Firebase project to actually deliver messages. See [`PUSH_AND_MULTIVIEW_NOTES.md`](PUSH_AND_MULTIVIEW_NOTES.md) for the full setup walkthrough.

## Channel Data

All channels are defined in the `CHANNELS` array inside `index.html`. Each entry has:

```json
{
  "name": "Channel Name",
  "url": "https://...index.m3u8",
  "category": "Category",
  "source": "Official broadcaster stream"
}
```

To add or remove channels, edit the array directly.

## Disclaimer

Every channel streams directly from its own broadcaster's official servers. No video is hosted, re-encoded, or stored. This directory only includes channels the broadcasters themselves distribute freely and publicly for live viewing.

## License

Streams are the property of their respective broadcasters. The code in this repository is provided as-is.
