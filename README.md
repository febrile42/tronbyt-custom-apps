# tronbyt-custom-apps

Apps served to a Tronbyt server via the per-user **custom apps repository**
setting (`app_repo_url`, under "Custom Apps Repository" in user settings — not
the "System Apps Repository" field above it). The server clones this repo and
scans `apps/<name>/`, so the layout mirrors
[tronbyt/apps](https://github.com/tronbyt/apps).

This exists to run an app on real hardware *before* it is merged upstream.

## apps/nightclock

A very dim clock, for use as a night mode below the panel's hardware brightness
floor. Landed here untested as a starting point; reviewed and revised in
subsequent commits before going on hardware.

## apps/flightsnearby-dev

A copy of upstream `flightsnearby_ha` (tronbyt/apps at `beac33e18`) for seeing
which plane you can hear. Upstream hard-codes a 1000 ft floor and picks the
lowest flight, so arrivals and departures near an airport never show. This
build adds, with upstream's behaviour as every default:

- **Minimum Altitude (ft)** — `0` includes low traffic; aircraft on the ground
  are always skipped.
- **Show: Closest (counting altitude)** — ranks by straight-line distance from
  home, so a plane overhead beats one low on the horizon.
- **Radar Range (km)** — upstream draws a fixed 50 km radar; match it to the
  FlightRadar24 integration's radius.
- Altitudes under 10,000 ft are shown in feet instead of rounding to `0k`.
- Without a Logostream key, the airline's square logo comes from FlightAware's
  image server (keyless, cached a day per airline). It is not an offered API,
  so if it stops answering the app falls back to the generic tail.

Upstream's aircraft table `db.star` is renamed `types_db.star` here: for custom
apps the server runs the first `.star` file in the directory alphabetically and
ignores the manifest's `fileName`.
