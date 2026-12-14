# Keeping the front page current

This app is one of the apps on https://mgilvryallen.github.io/ (repo `mgilvryallen/mgilvryallen.github.io`).
The front page shows the `description` in this app's `manifest.webmanifest`, read live, so the
manifest is where this app describes itself to the world.

Whenever a change adds, removes or renames something a person using the app would notice, update
in the same commit:

- `description` in `manifest.webmanifest`: one to three plain sentences on what the app does and
  its main features, in the same voice as the README. It is also the install prompt's text.
- the matching `<meta name="description">` in `index.html` (same text).
- the README's feature list.

If you can also reach the front page repo, update this app's fallback `about` line in its `APPS`
list to match (it's only shown if the manifest can't be read).

# How it's built

- One file, `index.html`. Data from the USGS Water Data APIs, no key:
  - newest readings: `ogcapi/v1/collections/latest-continuous/items` (every 15 minutes while open)
  - past week of flow: `ogcapi/v1/collections/continuous/items?parameter_code=00060&time=P7D` (every 6 hours at most)
  - this date's history: `statistics/v0/observationNormals` (once a day per gauge)
  - search: `monitoring-locations` with a CQL2 `filter` of `monitoring_location_name LIKE '%WORD%'` (names are in
    capitals; there's no ILIKE), then `latest-continuous` for those ids to keep only gauges reporting now
  - near me: `latest-continuous` with a `bbox`, geometry on, then names from `monitoring-locations`
  - place names: Open-Meteo's geocoding API (no key, CORS open) turns the typed text into a point, then the same `bbox` search lists gauges around it. Runs beside the name search; its nearby list shows when fewer than 5 gauges match by name. Mt/Mount, St/Saint, Ft/Fort and similar are treated as the same word in both searches. A trailing state ("or", "oregon") narrows the place, and places within 400 km of the last water picked (or near me) win over same-named ones elsewhere
- Gauges with flow (00060) are drawn by flow on a log scale. Gauges without it (lakes, mostly) are drawn by level:
  lake elevation (62614, 62615, 72275, 00062) or gage height (00065), in plain feet. Lakes (site type LK, or an
  elevation code) lie still.
  The old `waterservices.usgs.gov` is being shut down in early 2027; don't go back to it.
- Wildlife (`FAUNA`, `drawCreatures`): native species per 2-digit HUC region, read from the gauge's `hydrologic_unit_code` in `monitoring-locations` (cached as `river.where.{site}`; a rough lat/lon map stands in when there's none). Each entry's `where` tags (stream, lake, estuary, big, cold, columbia, coastbig, florida...) are checked against the site type, altitude, drainage area and today's flow and temperature in `fits()`. A small one comes every 35-95 s (first after 12-28 s), a big fish or mammal every 200-460 s (first after 70-160 s). Fish are drawn through the water, mammals and alligators at the surface with a ripple wake. `?creatures=often` shows them every few seconds; `?only=otter` shows just species whose name contains that text, from any region. `River.wildlife` holds the state.
- Keep requests few: without a key the USGS allows only light use. Everything is cached in
  `localStorage` (`river.*`) so the page opens offline with the last readings.
- `window.River` is the seam for a sound layer: `addLayer({ update(state), frame(dt, state, motion) })`.
  The drawing reads the same state, so sound and picture stay in step.
- `sw.js` caches only this app's own files. Bump `CACHE` when files are added or removed.
