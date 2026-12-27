# Map Viewer

Lightweight, offline-capable full-screen GeoJSON map viewer hosted on GitHub Pages with 1-tap **Open in Google Maps**, **Directions**, and **KML / GPX / GeoJSON** downloads.

## Usage

Create a secret (or public) GitHub Gist containing a `.geojson` file, then open:

```text
https://anastasiia-n.github.io/map/?gist=<GIST_ID>
```

## Features
- **Emoji & numbered pins:** Set `"emoji": "☕"` (or `"icon"` / `"marker-symbol"`) in any feature's `properties` to display an emoji on the pin, list badge, popup, and KML/GPX exports (falls back to `1`, `2`, `3` when omitted).
- **1-tap Google Maps:** Every pin popup and list item has **Open in Google Maps** and **Directions** buttons, plus a **Route in Google Maps** button for 2–10 stops.
- **Offline caching:** Opening a map once caches the app, pins/notes (`localStorage`), and viewed map tiles (Service Worker) so it keeps working with poor or no signal.
- **Exports:** Download any map as `.kml` (Google My Maps / Organic Maps), `.gpx` (Organic Maps / OsmAnd), or `.geojson`.
