# Beijing Parks Map

An interactive static map introducing 12 well-known parks in Beijing.

## Features

- Leaflet map with OpenStreetMap tiles
- GeoJSON point data for park locations
- Search and district filters
- Clickable markers and park list
- Local park images and source links

## Local Preview

Serve the folder over HTTP, then open the site in a browser:

```bash
python3 -m http.server 8289
```

```text
http://localhost:8289/
```

Opening `index.html` directly with `file://` is not recommended because browsers may block GeoJSON loading.
