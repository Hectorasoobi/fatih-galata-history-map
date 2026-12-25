# Fatih & Galata History Map

**Live map: [hectorasoobi.github.io/fatih-galata-history-map](https://hectorasoobi.github.io/fatih-galata-history-map/)** (in Turkish)

An interactive map of 120 historic places on Istanbul's old peninsula and in Galata, sorted by era and joined into five walking routes. I made it to plan photo walks around the old city.

![The map with its five routes and the filter panel](docs/map.jpg)

## What you can do

- **Filter by era:** Roman, Byzantine, Genoese, Ottoman and Republican, or only the places where several eras meet in one building
- **Filter by type:** mosques, churches and synagogues, cisterns, fountains and baths, palaces, bazaars, city walls and more (10 categories)
- **Follow a route:** five walks, each with its places in order
- **Search** names, neighbourhoods and descriptions, with Turkish letters handled correctly
- **Open a place** for a short history, a photo tip, entry notes and links to maps and street view
- **Tick off** the places you have photographed; progress is saved in your browser
- **Export** the current selection as KML (for Google My Maps or Google Earth) or JSON

![A place card for a building with four eras in one wall](docs/place.jpg)

## How it is built

Plain HTML, CSS and JavaScript with [Leaflet](https://leafletjs.com). No build step, no framework, no API key.

| File | Content |
|---|---|
| `index.html` | The whole interface: map, filters, place cards, exports |
| `data/spots.js` | The places, categories and routes the page loads |
| `data/spots.json` | The places as plain JSON |
| `data/fatih-galata-harita.kml` | Ready-made KML export of all places |

To run it, open `index.html` in a browser.

## Data

Coordinates come from OpenStreetMap (Nominatim) and Wikipedia; each place records which one in `coordSource`. Map tiles are from Esri. I built the map and put together the descriptions with AI-assisted tools, so treat the texts as a starting point for a walk and check opening hours before you go.

OpenStreetMap data is © OpenStreetMap contributors, available under the [ODbL](https://www.openstreetmap.org/copyright).
