# Map viewer

A static GeoJSON map viewer hosted on GitHub Pages. It loads pins from a GitHub Gist, opens them in Google Maps, caches viewed maps for offline use, and exports to KML, GPX, and GeoJSON.

## Usage

Put a `.geojson` file in a secret or public GitHub Gist and open:

```text
https://anastasiia-n.github.io/map/?gist=<GIST_ID>
```

You can also pass a raw GeoJSON URL with `?url=<RAW_URL>` or open `https://anastasiia-n.github.io/map/` directly to paste a Gist link or revisit maps already cached on your device.

## Pin properties

Each GeoJSON `Point` feature reads these optional fields from `properties`:

```json
{
  "type": "Feature",
  "geometry": { "type": "Point", "coordinates": [2.2945, 48.8584] },
  "properties": {
    "title": "Eiffel Tower",
    "emoji": "🗼",
    "description": "Champ de Mars",
    "category": "Landmark",
    "marker-color": "#e74c3c",
    "google_maps": "https://www.google.com/maps/search/?api=1&query=48.8584,2.2945"
  }
}
```

Pins without an `emoji` (or `icon` / `marker-symbol`) fall back to numbers. If `google_maps` is omitted, the viewer builds a Google Maps link from the pin's coordinates. When a map has between 2 and 10 pins, the toolbar also adds a link to open them as a route in Google Maps.

## Offline use, GPS, and downloads

Click Save offline in the toolbar to store a map's pins in `localStorage` (and Remove offline to clear it). The service worker caches the viewer and any OpenStreetMap tiles you look at, so saved maps reopen without a connection.

Tap GPS to track your live position with an accuracy ring, show distances to each pin in meters or kilometers, and sort the list by nearest.

The Export menu lets you download any map as `.kml` (for Google My Maps or Organic Maps), `.gpx` (for Organic Maps or OsmAnd), or `.geojson`.

## License

MIT
