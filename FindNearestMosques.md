# 🕌 Tool: `find_nearest_mosques`

Finds verified masjids and suraus within a given radius, sorted by distance, with ready-to-use navigation deep links.

---

## Parameters:

| Parameter | Type | Required | Description |
|---|---|---|---|
| `location_name` | string | Optional* | Plain-text location |
| `latitude` | number | Optional* | GPS latitude |
| `longitude` | number | Optional* | GPS longitude |
| `distance_km` | integer | Optional | Search radius in km. Defaults to `5`. |

## Returns per mosque:

| Field | Description |
|---|---|
| `name` | Official mosque name |
| `distance_km` | Distance from query location |
| `coordinates` | `{ latitude, longitude }` |
| `google_maps_link` | Direct Google Maps navigation URL |
| `waze_link` | Direct Waze deep link with auto-navigate |

## Example response:
```json
{
  "name": "MASJID JAMEK PEKAN KAJANG",
  "distance_km": 0.21,
  "coordinates": { "latitude": 2.997541, "longitude": 101.788168 },
  "google_maps_link": "https://maps.google.com/?q=2.997541,101.788168",
  "waze_link": "https://waze.com/ul?ll=2.997541,101.788168&navigate=yes&z=10"
}
```

## Example Queries
> *"I'm at Kajang, find me the nearest masjid."*
> *"Which mosque is closest to KLIA right now?"*

## Related Tools

- [`get_current_time`](GetCurrentTime) — use first to get current UTC before comparing with prayer times
- [`get_yearly_islamic_events`](GetYearlyIslamicEvents) — to identify which month Ramadan or other events fall in