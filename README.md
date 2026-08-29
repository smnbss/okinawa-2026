# Okinawa 2026 — five stays, mapped and ranked

A single self-contained page comparing five Booking.com properties on Okinawa main island
for 28 Sep – 10 Oct 2026, against a layered map of the island's best beaches, its food
areas, and the ten sights not to miss.

**Live page:** https://smnbss.github.io/okinawa-2026/

## What's in it

- **Five stays** ranked for location and sea view, with prices, guest scores and driving times.
- **Three map layers** — beaches, food, top-10 sights — switchable, with a full-screen view.
- **A scorecard** comparing each stay on top-tier beaches within 20/30 minutes, eatery counts
  within 2 km and 5 km, food areas within 30 minutes, and top-10 sights within an hour.

## How the numbers were made

- **Driving times** — routed on the real road network via [OSRM](http://project-osrm.org/),
  assuming free-flowing traffic.
- **Eatery counts** — `amenity=restaurant|cafe|fast_food|bar|pub` within each radius, from the
  [Overpass API](https://overpass-api.de/). OpenStreetMap undercounts rural Japan, so the ratios
  between the five matter more than the absolute figures.
- **Neighbouring land use** — military and industrial polygons within 5 km, also via Overpass.
- **Coordinates** — from each property's own Booking.com page; landmarks via
  [Nominatim](https://nominatim.openstreetmap.org/).
- **Base map** — [OpenStreetMap](https://www.openstreetmap.org/copyright) tiles, stitched and
  flattened to a static image. Map data © OpenStreetMap contributors, available under the
  [Open Database License](https://opendatacommons.org/licenses/odbl/).

## Layout

```
index.html    the whole page — markup, styles and script
okinawa.jpg   base map, zoom 12, 26.08–26.92 N / 127.58–128.33 E
yaka.jpg      close-up of Yaka Beach, Kin
```

No build step and no dependencies. Open `index.html` in a browser, or serve the folder.
