# Okinawa 2026 — twelve nights, two bases

A single self-contained page for the booked Okinawa leg of a Japan trip: **six nights on
Sesoko Island** (28 Sep – 4 Oct) and **six at Azama in the deep south** (4 – 10 Oct), mapped
against the island's best beaches, its food areas and the ten sights not to miss.

**Live page:** https://smnbss.github.io/okinawa-2026/

## What's in it

- **The two bases**, with what each puts within reach — beaches, sights and food, with driving times.
- **Three map layers** — beaches, food, top-10 sights — switchable, with a full-screen view.
- **Top-ten coverage** from each base, marking which sights fall to which half of the trip.
- **The 4 October transfer day**, routed through the mid-island west coast that neither base can
  reach comfortably: 63 extra minutes of driving against going direct.

## How the numbers were made

- **Driving times** — routed on the real road network via [OSRM](http://project-osrm.org/),
  assuming free-flowing traffic.
- **Eatery counts** — `amenity=restaurant|cafe|fast_food|bar|pub` within each radius, from the
  [Overpass API](https://overpass-api.de/). OpenStreetMap undercounts rural Japan, so the ratios
  between places matter more than the absolute figures.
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
```

No build step and no dependencies. Open `index.html` in a browser, or serve the folder.

## History

The first version compared five shortlisted properties and ranked them for location, sea view,
beaches and food. That comparison is in the git history — `git log -p` on `index.html`.
