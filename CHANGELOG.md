# Changelog

## [Unreleased]

### Added
- Browser build (`wasm32-unknown-unknown`, without default features): the map runs in the
  browser without a server. `web/build.sh` builds a static site: the server's page unchanged,
  `shim.js` handing its `/api/*` requests and event stream to a worker, where the monitor runs
  in WebAssembly on the browser's WebSockets, its state kept in the browser's database.
  Options of the command line from the page's address (`?area=u09t&depth=2`). No Tor, and
  relay failures are opaque in the browser (every one may recover).
- `service::Service`: the map's requests and event stream without a web server.
- `store::memory`: a store in memory saved as a JSON snapshot (the browser build's), checked
  by the same tests as the SQLite store.

### Changed
- The views, commands, area changes and the task publishing the deltas move from `server` to
  `service` (`server::model` stays); tasks, timers and WebSockets go through `rt` and `ws`.
  Native behaviour unchanged.

## [0.5.1] - 2026-12-19

### Fixed
- A temporary DNS failure ("Try again", `EAI_AGAIN`) no longer marks a relay dead. When the
  machine's resolver stopped answering for a moment, every relay was set aside at once and
  never tried again while the program ran: 0 relays listened, every channel retired. The relay
  is now "down" and the listener tries again with its backoff. An unknown host stays dead.
- A relay probed "down" at start-up (no answer in time, DNS failure) becomes "ok" when its
  connection opens. Before, the cell's details showed "down" for a relay that delivered events.
- An HTTP 429 answer (Too Many Requests) no longer marks a relay dead: the relay limits the
  rate of connections. The relay is "down" and the listener tries again with its backoff.
- A relay whose connection was abandoned, then found usable by a probe that ended later, is
  listened to again. Before, the page showed it "ok" while it stayed set aside.
- The "too many tabs" alert has a Close button. It stays until the user closes it, or until the
  live stream starts by itself.

### Security
- `Cargo.lock`: serde_json 1.0.157 (RUSTSEC-2026-0649, -0650, -0659) and url 2.5.9
  (RUSTSEC-2026-0592); serde 1.0.230 and pin-project-lite 0.2.19 replace yanked versions.

### Changed
- Dependencies: k256 0.14 and sha2 0.11; tokio 1.54.2, hyper 1.13.1, hyper-util 0.1.22,
  reqwest 0.13.5, rustls-pki-types 1.16.0, tracing 0.1.45, tracing-subscriber 0.3.24;
  cargo-deny-action 2.1.5. rustls stays at 0.23.46: 0.23.49 deprecates the ring provider,
  which this crate installs; the move to another provider is a separate change.

## [0.5.0] - 2026-11-06

### Added
- Relay strategy selector: `--strategy apps|airhop|a0|a1`, and a selector in the
  panel. The map listens where the chosen strategy reads (by default, the apps' choice); the
  counts then show the people a phone following it would reach. `POST /api/strategy` starts the
  monitor again on the same area; refused on a public map. geohash-relays from the tag
  `strategies-2026.11.06` of its branch `strategies`.

- For every strategy, whether each cell's phones exchange with bitchat iOS and Android as
  released, unchanged: a green, red or grey badge per app in the cell's details,
  and in the panel the number of watched cells that exchange. Under the apps' strategy, iOS
  with Android.

- "scenarios" beside the strategy selector: the scenarios and our conclusions, the document of
  the latest public release (`scenarios.md`).
- The strategy list shows every strategy of geohash-relays: "Today (AS)", A0, A1, "AirHop
  (A8)", and A2 to A6 greyed out with what the map lacks for each.

### Fixed
- The lines from a hovered cell to its relays end on each relay's own pin: relays at one point
  (a data centre) no longer give one line for several. The cell's details say how many relays
  share a place, and the lines of unreachable relays are drawn under the others.
- After an area change, a page could get only the new monitor's deltas, without the `hello`
  that starts it over, when the push loop found no monitor during the change.

### Changed
- The note on presences is one short line, the whole rule in its tooltip (levels 2, 4 and 5
  only, not teleported, not the Bluetooth mesh).
- Dependencies: thiserror 2.0.21, axum 0.8.9, hyper-util 0.1.21 (Dependabot #2, #3, #5).
  Dependabot groups the minor and patch Rust updates into one weekly PR; each major one
  still comes alone.

## [0.4.1] - 2026-10-30

### Security
- A public map (`--behind-proxy`, or a non-loopback `--listen`) no longer looks places up for
  its pages (lot 26, D27): it has no login, so anyone could send requests to BAN and Nominatim
  from the server (`/api/area`, `/api/place`). They take geohashes only, unless
  `--geocode-public`. The area given on the command line can still be a place.

## [0.4.0] - 2026-10-30

### Added
- The area change shows at once on every page (lot 25), whoever asks (the console over the
  map, another tab): SSE event `area` and `changing` in `hello`; the field takes the new cell,
  the button says "⏳ changing…", and the area's line "⏳ #cell…", visible when the panel is
  folded, until the new `hello`, or back if the change fails.
- The version on the panel's title line (lot 24): the `v*` tag of the build, else the first 7
  characters of its commit (`build.rs`, `BITCHAT_BUILD_VERSION` when packaging from a copy
  without `.git`), `VERSION`, `params.version` in `hello`. The approximate name of the area
  moves next to the area, from under the field: both stay visible when the panel is folded.
- Places for the area (lot 23, D26), feature `geocode` (default), with
  [geohash-lookup](https://github.com/wvmscs/geohash-lookup) `v0.1.1`: the command line's
  area and the page's area field take `#u09t`, a place or an IP address (`--geoip-db`, the
  DB-IP file downloaded there if missing), resolved to the finest cell that holds it, from
  2 characters to one level above the finest channel watched. `POST /api/area` answers the
  `place` found; `GET /api/place?geohash=` names a cell approximately (cached), shown under
  the area field with its data credit; `params.geocode` in `hello`. `geocode::Places`,
  `Error::Geocode`, `Error::PlaceNotFound` (`404 place_not_found`, `502 geocode`). Typed
  texts are never logged.

## [0.3.1] - 2026-10-29

### Changed
- geohash-relays 0.1.1 (tag `v0.1.1`): its public opening, same code as 0.1.0.

### Added
- Behind a TLS proxy (lot 22, D25): `--behind-proxy https://<name>` (`ServerConfig::proxy`,
  `ProxyConfig`, `Net`) serves clear HTTP to a proxy that does the TLS (Cloudflare Tunnel,
  NGINX, Caddy). Every request must come from `--proxy-from` (default the loopback), say it
  reached the proxy in HTTPS (`X-Forwarded-Proto`, `Forwarded` or `CF-Visitor`) and carry the
  public name; at start a probe of `https://<name>/.well-known/bitchat-proxy-check` must get
  this start's token back (`--no-proxy-check`). `Server::public_url`, `Error::Proxy`, a
  `public:` line on stderr. Configurations in `docs/behind-proxy.md`.

### Changed
- `geohash-relays` fetched over HTTPS at its tag `v0.1.0` (was SSH, branch `main`).

### Added
- Opening to the public: `SECURITY.md`, `CONTRIBUTING.md`, issue and pull request templates, CI (fmt, clippy, tests, `cargo deny`), `deny.toml`, Dependabot; actions pinned by commit.

## [0.3.0] - 2026-10-29

### Changed
- Relay directory and relay choice come from the `geohash-relays` crate (lot 21), the same code bitchat-console uses: `directory::{RelayDirectory, DirectoryRelay, Platform, normalize_url, IOS_LIST_URL, ANDROID_LIST_URL}`, `select::{GeoRelay, Selected}` and `GEO_RELAY_COUNT` are re-exports; `select::{geohash_center, closest, select_both}` still return this crate's `Error`. Same public paths, same results.

### Removed
- The crate's own copy of the CSV parsing and selection code, its `tests/select.rs` (tested in `geohash-relays`) and the `geohash` dependency.

## [0.2.2] - 2026-10-28

### Changed
- Own Cargo workspace (`[workspace]` in `Cargo.toml`), like bitchat-console and bitchat-launcher: the crate builds the same anywhere, with its own `Cargo.lock` (it was out of date: built inside an enclosing workspace, it used that one) and its own `target/`.

## [0.2.1] - 2026-10-28

Faster starts and area changes (lot 20): about 0.5 s instead of 8 to 10 s.

### Changed
- Relay probes: a verdict in the database younger than `verdicts_fresh_for` (1 h) is used without probing again. Before listening, only the relays of the area's own channel (`g` = the area) are probed; the others are probed in the background and set aside as their verdicts come (`probe_in_background`, on by default). `probe::probe_where`, `Status::parse`.
- Map page: after an area change it shows the level of the area's subdivisions, not the level kept in the URL for the previous area.
- Relay lists are not downloaded again at start when the database has one from the same source loaded less than `reload_every` (24 h) ago, nor at an area change (lot 20); the next reload comes 24 h after that load. `--reload-lists` (`MonitorConfig::reload_lists`) downloads them at start anyway.

## [0.2.0] - 2026-10-28

### Added
- The watched area changes while the map runs (lot 19, D23): `POST /api/area {"geohash"}`, and an area field with a "Watch" button in the page's panel. The area is checked first (geohash, channel cap) and nothing stops if it is refused; then the monitor starts again on it with the same database, and the open pages get a new `hello` and frame the new area. A start that fails goes back to the previous area. `server::serve_with` takes a `Relaunch` (list sources or fixed lists, database path); `serve` keeps a fixed area (`409 area_fixed`). `monitor::check_area`, `Published::starting_at`, `Published::params`, `Error::AreaFixed`.
- bitchat-console follows its cell with the map: it asks for the parent of its cell.

## [0.1.0] - 2026-10-28

First version: the library (step 1) and the live map server with its `bitchat-geohash` binary (step 2).

### Fixed
- Binary: a missing `--tls-cert` or `--tls-key` file is reported at once, with the directory relative paths start from, instead of after the relay lists and probes.
- Map page over HTTP/1.1: a hidden tab lets go of its live stream after 10 s and takes it back when shown (D22). Each open stream holds one of the browser's 6 connections per host, and past them a new tab could not even load the page. HTTPS (HTTP/2) carries every stream on one connection.
- Map tiles blocked by OpenStreetMap under Firefox (403 "Access blocked"): the tile requests now carry the page origin as `Referer` (Leaflet `referrerPolicy`), as the OSM tile policy requires; the rest of the page keeps `no-referrer`.
- Map page: cells without colour can be hovered and clicked inside (transparent fill; an unfilled SVG shape only reacts on its outline).
- Relay choice: each app's own rule (step 2, lot 11 bis, from the relay selection corrections, geohash-relays' [relay-selection-corrections.md](https://github.com/wvmscs/geohash-relays/blob/strategies/docs/relay-selection-corrections.md)). iOS keeps one entry per normalised host (first coordinates) and takes exactly 5 by (distance, host); Android keeps raw lines (`host` and `host:443` are two entries) and takes exactly 5 by distance, stable, so it can pick a server twice. No more ties beyond the 5th slot.

### Changed
- `Push::Hello.params` is boxed (same JSON).
- CSP allows `data:` images (Leaflet's blank tile).
- `AggregatorConfig::k_threshold` defaults to 0: every count is shown, level 6 included (D20). The threshold stays available as an option.
- `RelayDirectory::parse(csv, platform)` and `directory::fetch(source, platform)` take the app; header lines are skipped wherever they are (`relay url…`). `normalize_url` strips any scheme except `ws://`.
- `Selected.android` and `CellRelay.android` are `Vec<usize>` (0, 1 or 2 ranks).
- An iOS list with a host at two coordinates (`RelayDirectory::conflict`, `Error::RelayListConflict`) is rejected as the app does: the last valid list in the database is used, or the current one on reload; with none, it is used with a warning (D18).

### Added
- `README.md` with a screenshot of the map (`docs/map.jpg`), how to run it over HTTP and HTTPS (step 2, lot 18).
- `bitchat-geohash` binary, full command line (step 2, lot 17): the spec's options (`--levels`, `--max-cells`, `--window`, `--inactivity`, list sources, `--no-probe`, `--reinstate-all`, `--forget-descents`, `--open`, `--verbose`…), a start-up summary on stderr (channels, relays and verdicts) then `map: <url>`, exit code 2 for a wrong command line and 1 for a start-up failure, with messages in the command line's words (busy port checked before the probes). `cli` module: option parsing shared with the `watch` example.
- Map layers (step 2, lot 16): relays (pins by status and platform, on a ring when they share coordinates, popup, lines from the hovered cell) and meshes (activity of the channels inside, levels 2 to 6, level 3 included). Server: `meshes` in `hello` and a `meshes` SSE message, `Params.mesh_levels`, `Published::update_meshes`. Both layers kept in the URL.
- Preview of the level below on hover (D21): `Monitor::preview` listens for a while to the channels of the next level inside a cell, saves nothing, and drops them from the plan `MonitorConfig::preview_for` (5 min) after the latest request unless a descent keeps them; previews give way, oldest first, under `max_channels`. `ListenPlan::remove`, `Aggregator::forget`, `MonitorEvent::Removed`, `CellStats.preview`, `CellView.preview`, `POST /api/preview`. The page asks after 400 ms over a cell, draws the channels below inside it and sums them up in the tooltip.
- Map page: going up a level from the list or the URL refits the map to the coarser cells in view.
- Map page interaction: click a watched cell to descend one level (refusals shown, with the real count over the cap), go back up one or several levels from the same menu, click a retired cell to reinstate it, "Reinstate all" with confirmation, breadcrumb to go back up, level and scale kept in the URL (step 2, lot 15).
- Map page: one rectangle per channel coloured by participants or messages (log scale, viridis), one level shown at a time, hover details (counts, relays with ranks and status, divergence), status panel, live updates in place from the SSE stream with automatic resume, "too many tabs" message, light and dark, 360 px. `view.js` (pure helpers, `node --test tests/js/`). Binary: `--depth`, `--tiles`, `--tiles-attribution` (step 2, lot 14).
- Optional TLS for the server (`ServerConfig::tls`, `TlsFiles`): HTTPS with a given certificate and key, HTTP/2 or HTTP/1.1 by ALPN; `Host` checked against the certificate names; `Error::Tls` for unreadable or mismatched files; a non-local address needs TLS unless `insecure_remote` (`Error::RemoteWithoutTls`). Binary: `--tls-cert`, `--tls-key`, `--insecure-remote`. Frozen test certificates in `tests/data/tls/` (step 2, lot 13 bis).
- `server::serve` (`ServerConfig`, `Server`): live map server around a running `Monitor`: `/api/state`, `/api/events` (SSE: `hello` then deltas, pushed at most once per second), `POST /api/descend` and `/api/reinstate` with JSON errors; `Host`, `Origin` and `Content-Type` checks, CSP, bounded bodies and streams; loopback only unless `allow_remote` (`Error::RemoteListen`). The binary takes a geohash and serves the live map (step 2, lot 13).
- `server::model`: what the browser receives: `CellView`, `MeshView`, `RelayView`, `StatusView`, `Params`, SSE messages (`Push`: `hello`, `cells`, `removed`, `relays`, `status`, with a sequence number) and deltas computed once for all browsers (`Published`). A participant count hidden by the k threshold is `"low"` (step 2, lot 12).
- `monitor`: channels added while running (`Monitor::descend`, `Monitor::watch_channels`), listened to at once, new relays probed in the background, kept across restarts (migration `0002_channel_origin`, `forget_descents`); `Monitor::relays()` (`RelayInfo`); change notifications (`Monitor::subscribe`, `MonitorEvent`). `ListenPlan::extend`. `watch`: `descend <geohash>`, `--forget-descents` (step 2, lot 11).
- Feature `server` (default) and the `bitchat-geohash` binary: axum router serving the map page and its built-in files, Leaflet 1.9.4 included (step 2, lot 10).
- Crate skeleton: modules of step 1, `Error` type, protocol constants.
- `directory`: relay list parsing (`RelayDirectory`, `Platform`, `normalize_url`).
- `select`: the apps' relay choice per channel (`closest`, `select_both`), ties for the last slot included.
- `channels`: channel levels (`Level`), validation, enumeration with a cap (`enumerate`, `count`).
- `plan`: listen plan (`ListenPlan`): relay → channels, `#g` subscriptions in stable groups, retire/reinstate, dead relays, diff between plans.
- `store`: SQLite store with append-only, versioned migrations (`0001_init`), writer thread (`StoreWriter`), relay list fallback, channel states, per-minute cell counters.
- `probe`: relay probe (`Status`, `Verdict`, `probe_relays`), `install_crypto_provider()`.
- `aggregate`: `Aggregator` (deduplication, signature check, sliding window, inactivity, k threshold, meshes, per-minute buckets).
- `listener`: one task per relay connection, plan sync, reconnection with jittered backoff, AUTH ignored, abandon on dead or AUTH-only relays.
- `monitor`: `Monitor` control loop: retirement of inactive channels (logged at INFO, kept across restarts), reinstatement, snapshots, status.
- Relay list sources (`ListSource`, `ListSources::official()`, `fetch`), `Monitor::start_from_sources` with fallback on the last valid list and reload every 24 h.
- `examples/watch.rs`: terminal monitor (plan, relay verdicts, refreshed table of active cells, stdin commands).
- Frozen relay lists in `tests/data/` (iOS `online_relays_gps.csv`, Android `nostr_relays.csv`).

### Changed
- `Cargo.lock` committed: standalone builds are reproducible (same versions as the local workspace).
- No dependency on the earlier prototype any more: `nostr` module (NIP-01 event, Schnorr verification with `k256`, filter, `unix_now`); tests use an integrated NIP-01 relay (`tests/common/relay.rs`). The crate builds on its own.
- License: GPL-3.0-only (the repository's `LICENSE`).
- Default inactivity delay before a channel is retired: 15 min (was 5 min).
- `normalize_url` keeps an explicit `ws://` (local test relays).
- Swift package moved to `swift/`.
