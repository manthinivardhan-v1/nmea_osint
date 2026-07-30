# NMEA Track Mapper

Single-file web app that turns a raw NMEA log into a map with deviation analysis.

Drag a `.nmea` / `.log` / `.txt` file onto the drop zone, or paste sentences
directly. Nothing is uploaded — parsing and all analysis run in your browser.

## Run

Open `index.html` in a browser. That's it — there is no build step and no
server required.

To serve it locally instead:

```bash
python3 -m http.server 8777   # then open http://localhost:8777
```

## Deploy

Static site — no build step, no dependencies to install. Vercel serves
`index.html` at the root as-is.

**From the dashboard:** import this repo at
[vercel.com/new](https://vercel.com/new). Leave *Framework Preset* as **Other**
and leave the build and output settings blank — there is nothing to build.

**From the CLI:**

```bash
npm i -g vercel
vercel        # preview deployment
vercel --prod # production
```

`vercel.json` only disables caching on `index.html`; the deploy works without
it.

Note that the map tiles and the Overpass "Nearby places" queries are fetched
from third-party services at runtime, so the deployed page needs outbound
network access from the browser — it is not usable fully offline.

## What it does

- **Parses** `GGA`, `RMC`, `GLL` from any talker (`$GP`, `$GN`, `$GL`, `$GA`…),
  verifies the `*XX` checksum, drops invalid-fix sentences, and merges the
  GGA+RMC pair of the same epoch into one fix.
- **Maps** the track as a polyline with per-fix markers coloured green→red by
  deviation. Click any marker or table row for time / lat / lon / deviation /
  speed / course / altitude / HDOP / sats.
- **Deviation** — cross-track distance in metres, computed in a local ENU plane,
  against one of three references:
  - `start→end straight line` — signed perpendicular offset from the chord
  - `best-fit line` — least-squares principal axis through all fixes
  - `smoothed track` — offset from a moving average (isolates GPS jitter/outliers)
- **Deviation profile chart** — click or hover to jump to that fix on the map.
- **Threshold slider** — flags every fix beyond N% of max deviation (white ring
  on the map, dashed lines on the chart, count in the stats grid).
- **Stats** — fix count, path length, duration, avg/max speed, straight-line
  distance, max/mean/RMS deviation.
- **Toggles** — track line, points, baseline, deviation rays (each fix to its
  closest point on the reference), index labels.
- **Basemaps** — Carto Dark/Light, OSM, Esri Satellite, OpenTopoMap.
- **Find stops** — detects where the vessel stopped or loitered. Ground speed is
  derived from position deltas rather than the RMC speed field (many loggers emit
  a constant or stale speed — this file reports a flat 38.9 kn throughout, which
  is wrong). A stop is a run of ≥5 fixes moving slower than 25% of the track's
  median speed; each is marked `S1, S2…` with a 120 m circle and listed with its
  fix range, clock time and duration.
- **Export** — CSV (with the deviation column), GeoJSON, GPX.

## Nearby places

Queries live OpenStreetMap data through the public Overpass API — no API key,
no account. Pick any of the 10 category chips (food & drink, shops, hotels,
attractions, parks & leisure, transport, health, banks & ATMs, fuel & EV,
public services), set a radius (50 m – 2 km), and search in one of three scopes:

| Scope | What it does |
|---|---|
| Along whole track | every place within R metres of *any* point on the track |
| Around selected fix | places near the one fix you clicked |
| In current map view | everything in the visible rectangle |

Results are listed nearest-first with their distance from the track; click a row
or a map pin for name, cuisine/type, address, opening hours, phone, website and
an OSM link.

Implementation note: Overpass times out (HTTP 504) on a long `around:` polyline,
so the query asks for the track's bounding box — which is index-backed and fast —
and the radius filter is applied client-side against a thinned copy of the track.
Two Overpass mirrors are tried in order if the first is busy or rate-limited.

## Privacy

Your track never leaves your browser — the file is read locally and all parsing,
deviation and stop analysis run client-side. The only outbound requests are map
tiles and, if you use *Nearby places*, an Overpass query containing the searched
bounding box.
