# RaceRoom Leaderboards Cache Generator

A Go application that collects RaceRoom Racing Experience leaderboard data and
exports searchable, compressed JSON for a separate frontend. It runs as a
background process; it does not serve a website or HTTP API.

## Features

- Fetches paginated leaderboards for the configured track and car-class combinations.
- Builds a sharded driver index, search aliases, and a team index.
- Exports driver rankings by poles, podiums, drivers bested, average bested,
  and entries, overall and by class or superclass.
- Exports popular track/class combinations, multiplayer positions, and ranked
  series, including rounds, eligible cars, schedules, and race settings.
- Refreshes leaderboards every three hours by default, with manual full or
  targeted refreshes. Existing cache data remains available during refreshes.
- Discovers RaceRoom's internal API from its client bundles rather than
  hard-coding endpoint IDs; upstream protocol changes can still require code
  updates.

## Getting started

Requires Go 1.21 or later and network access to RaceRoom.

```bash
go build -o r3e-leaderboard .
./r3e-leaderboard
```

Run the program from the directory where you want the `cache/` directory to be
stored. On first run it fetches the configured leaderboards; on subsequent
runs it uses existing cached data where available.

## Generated data

Paths are relative to the working directory. Files ending in `.json.gz` contain
gzip-compressed JSON; for example, inspect one with
`gzip -dc cache/ranked_series.json.gz`.

| Path | Contents |
| --- | --- |
| `cache/index/metadata/` | Driver identities, sharded by normalized name |
| `cache/index/entries/` | Driver leaderboard results, sharded by normalized name |
| `cache/index/mirror.json.gz` | Search aliases, including accented names |
| `cache/index/teams.json.gz` | Team index |
| `cache/combinations/` | All non-empty and top 1,000 track/class combinations |
| `cache/stats/index.json` | Manifest for overall, class, and superclass statistics |
| `cache/mp_pos/` | Active and inactive multiplayer positions |
| `cache/ranked_series.json.gz` | Ranked-series metadata, when available |
| `cache/tracks/` | Cached leaderboards by track and class |
| `cache/status.json` | Refresh progress, counts, failures, and API discovery warnings |

### Driver index

The metadata and entries directories contain `{a-z,_}.json.gz` shards. Keys
are normalized driver names: lowercase, with whitespace normalized and common
accents folded. The first ASCII letter selects the shard; other initial
characters use `_`. The mirror file contains both folded and lowercase
accented aliases for search.

A metadata shard maps each normalized name to an array of identities with
`name`, `path_id`, `avatar`, `country`, `team`, and `rank`. An entries shard
maps the same name to leaderboard results with `path_id`, `position`,
`laptime`, `car`, `car_class`, `difficulty`, `track_id`, `class_id`,
`date_time`, and `total_entries`. Multiple people can share a name; use
`path_id` to distinguish them when available.

For example, `cache/index/metadata/a.json.gz` might contain:

```json
{
  "alex driver": [
    {
      "name": "Alex Driver",
      "path_id": "12345",
      "avatar": "",
      "country": "Belgium",
      "team": "Example Team",
      "rank": "B"
    }
  ]
}
```

### Combinations and statistics

`cache/combinations/all_combinations.json.gz` contains all non-empty
track/class combinations; `top_combinations.json.gz` contains at most 1,000.
Both have a `count` and a `results` array, sorted by entry count. Each result
contains `track`, `track_id`, `class_id`, `class_name`, and `entry_count`.

`cache/stats/index.json` lists the generated overall, class, and superclass
statistics files. Rankings include pole positions, podiums, drivers bested,
average drivers bested, and entries.

### Ranked series

`cache/ranked_series.json.gz`, if present, contains an `updated_at` timestamp
and a `series` array. Each series includes its current round, race format and
schedule. Rounds include status, timing, track/layout, eligible classes and
cars, and registration details. Times such as `starts_at` and `ends_at` are
preserved as Unix milliseconds; schedule settings retain the API's units.

Example (abridged):

```json
{
  "updated_at": "2026-11-16T19:18:42Z",
  "series": [
    {
      "id": "series-id",
      "name": "Touring Car Series",
      "eligible_classes": [{"id": "class-id", "name": "WTCR 2018"}],
      "format": {
        "practice_minutes": 5,
        "qualifying_type": "leaderboard",
        "qualifying_minutes": 0,
        "races": [
          {"format": "minutes", "length": 15, "rolling_start": false, "estimated_minutes": 15}
        ],
        "fixed_setup": true,
        "mandatory_pitstop": "none",
        "fuel_usage": "normal",
        "tire_wear": "normal",
        "incident_limit": 30,
        "reversed_grid_places": 0,
        "damage": "full"
      },
      "schedule": {
        "cadence_minutes": 120,
        "anchor_minutes": [90],
        "daily_times": [],
        "weekdays": []
      },
      "current_round": 2,
      "rounds": [
        {
          "number": 2,
          "status": "active",
          "track": {
            "track_id": "track-id",
            "layout_id": "layout-id",
            "name": "Nürburgring",
            "layout": "Nordschleife"
          },
          "eligible_classes": [{"id": "class-id", "name": "WTCR 2018"}]
        }
      ]
    }
  ]
}
```

Ranked-series metadata refreshes at startup and hourly. Multiplayer positions
refresh at startup. Avatar URLs are refreshed weekly, by default on Monday at
04:00 server local time. If ranked-series discovery fails, the last successful
export is retained and retried on the next interval. Ranked-series metadata
does not trigger targeted leaderboard refreshes; full refreshes fetch the
configured track/class combinations.

### Status

`cache/status.json` includes `fetch_in_progress`, scrape and index timestamps,
counts, memory usage, failed fetches, and API discovery warnings.

- `total_unique_tracks` counts configured tracks;
  `total_combinations` is configured tracks multiplied by configured classes.
- `track_count` counts indexed combinations with entries; `total_entries`
  includes entries without an indexable driver. `total_drivers` counts
  distinct profile IDs, excluding name-only fallbacks.
- `total_fetched_combinations` counts cached files, including empty combinations.
- `failed_fetch_count` and `failed_fetches` describe failures still unresolved
  after retries in the most recent completed full refresh. A successful full
  refresh clears them; targeted refreshes, startup loading, and cancelled full
  refreshes do not replace them.
- `api_discovery_failed` and `api_discovery_errors` report discovery failures
  or a rediscovered protocol that is still stale, separately for `leaderboard`,
  `profile`, and `series`. Warnings persist across restarts and clear only
  when the newly discovered protocol successfully serves a request. Cancelled
  requests do not create or clear warnings. This is not a general health check:
  unattempted operations and unrelated request or export failures are not
  reported by this flag.

## How RaceRoom API discovery works

RaceRoom does not expose a static JSON file for the ranked-series data. Its
pages load JavaScript bundles containing the client code that calls its
internal API. This application downloads the relevant page and its same-origin
bundles, then inspects their text; it does **not** execute the JavaScript.

The data endpoints use paths in the form
`https://game.raceroomracing.com/iapi/<opaque-id>`. `/iapi/` is an internal
route, not a documented stable public API. The hexadecimal path segment is an
opaque endpoint identifier generated by the site; it is not an API key, an
`xr` token, or a permanent API name. The application does not hard-code it.
Discovery associates candidate paths with response decoders and schemas, then
selects the endpoint whose schema matches the requested data. This matters
because a bundle can contain many unrelated API paths.

| Data | Discovery page | Schema used to identify the endpoint |
| --- | --- | --- |
| Leaderboards | `/leaderboard/` | Results and response status |
| Driver profiles and avatar URLs | `/leaderboard/` | User ID, avatar URL, and response status |
| Ranked series | `/ranked/series` | Series and response status; series items also have rounds and a current-round index |

These are separate operations and response schemas, even though they share the
`/iapi/<opaque-id>` route pattern. The bundle also supplies the `xr` request
header value, separate from the opaque ID, and the response XOR encoding
parameters. Requests are POSTs with operation-specific JSON bodies, such as
leaderboard filters and page offset, a profile user ID or name, or the
ranked-series `knownVersion`.

Responses are not necessarily JSON. Leaderboard and ranked-series data use
the `application/javascript-binast` binary format: the application reverses
the discovered XOR prefix encoding and decodes the protobuf-style fields into
Go data structures. Profile responses may be binary or JSON. Ranked-series
data is then exported as gzip-compressed JSON.

Endpoint IDs and request metadata can change with a site release without
requiring a hard-coded ID update. This does not guarantee compatibility with
all upstream changes: changes to schema fields, protobuf field layout, or
encoding can still require decoder updates. See the status file and logs if
discovery fails.

To check discovery against the live RaceRoom site:

```bash
R3E_LEADERBOARD_INTEGRATION=1 go test -v -run 'TestRaceRoom(Leaderboard|RankedSeries)DiscoveryIntegration' ./internal
```

These opt-in tests make network requests to RaceRoom.

## Configuration and operations

Defaults are defined in [`internal/config.go`](internal/config.go); changing
them requires rebuilding. Full refreshes default to every three hours, based on
the previous scrape start. An overdue refresh runs at startup; without a
previous scrape, the initial schedule uses the configured local-time anchor
(02:00 by default). If a refresh takes longer than the interval, the next
starts after it finishes.

Startup reuses an existing sharded index where available, loads cached
leaderboards, and fetches missing or stale combinations. Refreshes write
new data into a temporary cache before promotion and update the index; an
interruption does not require deleting the existing cache. Temporary files left
by an earlier run are considered for promotion at startup. Promotion happens
per file, not as one atomic replacement of the entire cache.

`MEMORY_LIMIT_MB` optionally sets a soft Go memory limit in MiB. The avatar
backfill weekday and time, multiplayer position limit, and API throttle are
also configured in `internal/config.go`. A missed or interrupted avatar
backfill waits for the next scheduled run; the last completed time is recorded
as `last_avatar_refresh` in `cache/status.json`.

To request a refresh, create `cache/refresh_now` in the application's working
directory:

```bash
# Empty file: full refresh
: > cache/refresh_now

# Track ID: all classes; track-class pair: one combination
printf '1693\n5276-8600\n' > cache/refresh_now
# Query-string form also works
printf 'track=6164&class=1685\n' >> cache/refresh_now
```

The file is checked every 60 seconds and removed when detected. If a fetch is
already in progress, the request is skipped rather than queued. `touch` also
requests a full refresh if the file did not already contain targeted requests.

For Linux deployment, systemd, nginx, HTTPS, swap, and troubleshooting, see the
[server setup guide](deploy/SERVER_SETUP.md). For the optional access-log
dashboard, see the [nginx dashboard guide](deploy/NGINX_DASHBOARD_SETUP.md).

## Testing

```bash
go test -v ./...
```

See the [test guide](internal/TESTING.md) for focused runs. Live RaceRoom
discovery tests are opt-in, as described above.

## License

[GNU General Public License v3.0](LICENSE).

Disclaimer: All code is written by AI

***

Built with ❤️ for the RaceRoom community