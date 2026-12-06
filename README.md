# BOHR Music App

BOHR is a browser-based music app prototype backed by a Node.js service for Audius music discovery, LRCLIB lyrics, user accounts, saved libraries, and shared playback state.

> **Current status:** The bundled player interface is still a demo. `public/app.js` uses built-in sample tracks and simulated playback progress; its music cards, player, and sample lyrics are not yet connected to the live search, stream, lyrics, or WebSocket endpoints below. The account and library interface does use the backend. The backend's live music API is available for a frontend to connect to.

It uses two open-source services, with no API keys needed:

- **[Audius](https://docs.audius.co)**: open-source, decentralised music network. Search, trending, artists, playlists, and full-length audio.
- **[LRCLIB](https://lrclib.net)**: open-source lyrics database with time-synced lines.

```
npm install
npm start                # http://localhost:8080
```

The server also hosts the web app in `public/`. The default settings are enough for local use. If you copy `.env.example` to `.env`, note that `npm start` does not load `.env` automatically; start the server with `node --env-file=.env src/server.js` to use those values. Docker Compose reads `.env` for you.

Needs Node.js **22.13 or newer** (the app uses Node's built-in `node:sqlite`). The HTTP side is plain `node:http`, so there is no framework to patch.

## Run with Docker Compose

Compose expects a `.env` file. Copy the example, then build and start the service:

```powershell
Copy-Item .env.example .env
docker compose up --build -d
```

Open [http://localhost:8080](http://localhost:8080). The database and automatic backups use the persistent `dbdata` volume. To check logs or stop the service, use `docker compose logs -f` or `docker compose down`.

For a deployed site, set `ALLOWED_ORIGINS` in `.env` to the exact browser origin or origins, and serve the site over HTTPS. The Compose file runs with `NODE_ENV=production`, which enables secure session cookies by default.

## Playing audio

Each track has `streamUrl: "/api/tracks/<id>/stream"`. Put it straight into an `<audio>` element. The API answers with a redirect to the audio file, so audio bytes never pass through this server and bandwidth does not depend on it.

```js
audio.src = `${API}${track.streamUrl}`;
```

Lyrics come as `{ synced: [{ t: <ms>, text }], plain, instrumental }`. Highlight the last line whose `t` is at or before the current playback position.

## API

Music-provider routes are `GET`; account and library routes below use additional methods. Errors are `{ "error": { "code", "message" }, "requestId" }`. Music-provider responses have `X-Cache: hit | stale | miss`.

| Route | Notes |
|---|---|
| `/api/search?q=&type=track&limit=20` | `type`: `track`, `artist`, `playlist`. `limit` 1 to 50 |
| `/api/trending?genre=&time=week&limit=20` | `time`: `week`, `month`, `year`, `allTime` |
| `/api/tracks/:id` | One track |
| `/api/tracks/:id/stream` | 302 redirect to the audio file |
| `/api/tracks/:id/stream-url` | Same URL as JSON `{ id, url }` |
| `/api/tracks/:id/lyrics` | Synced and plain lyrics (empty when none exist) |
| `/api/artists/:id`, `/api/playlists/:id` | Artist or playlist with its tracks |
| `/health` | Liveness, never rate limited |
| `/ready` | Readiness: loop lag, memory, per-provider breaker state, cache and sync stats. 503 while draining or overloaded |
| `/metrics` | Prometheus text. Off unless `METRICS_TOKEN` is set, then needs `Authorization: Bearer <token>` |

A track is `{ kind, id, title, artist, artistId, durationMs, thumb, genre, plays, permalink, streamUrl, playable }`. Tracks Audius gates behind a signature are hidden from lists.

## Accounts and library

The web app in `public/` is served by this same server, and the sidebar profile row is connected to a SQLite database (`node:sqlite`, so there is no extra dependency; Node 22.13 or newer).

| Route | Purpose |
|---|---|
| `POST /api/auth/register`, `/login`, `/logout`; `GET /api/auth/session` | Create an account, sign in and out, restore the session on page load |
| `GET/PATCH /api/me` | Profile: display name, bio, avatar colour (a fixed palette) |
| `POST /api/me/password`, `POST /api/me/delete` | Change password (signs out other devices), delete the account (both ask for the password) |
| `GET /api/me/export` | Everything stored about the person, as one JSON file |
| `GET/PUT /api/me/settings` | Volume, mute, shuffle, repeat, last track (known keys only) |
| `/api/me/playlists[/:id[/tracks[/:trackId]]]` | Playlists: create, rename, delete, add and remove tracks |
| `/api/me/favourites[/:trackId]`, `/api/me/history` | Favourites and recently played |

Security: scrypt password hashes (cost stored in each hash, so it can be raised later), random 256-bit session tokens of which only the SHA-256 is stored, `HttpOnly; SameSite=Lax` cookie (`__Host-` and `Secure` in production), CSRF refused through Origin and `Sec-Fetch-Site` checks plus JSON-only bodies, per-IP limits on sign-in and sign-up, per-account lockout after 5 failures, and identical answers for "no such account" and "wrong password". Every library query is scoped to the signed-in user, and another person's playlist answers exactly like one that does not exist.

Durability: WAL mode, versioned migrations (a copy of the database is saved before any upgrade, and a database from a newer version is refused), an integrity check at start-up, a verified daily backup in `DB_BACKUP_DIR` (last 7 kept), expired sessions purged hourly. **Keep `./data` on a persistent volume**; `docker-compose.yml` mounts one at `/data`. Run one instance per database file.

```
node scripts/e2e.cjs [screenshotDir]   # real-browser check of the whole flow (needs Playwright)
```

## Sync

Connect to `ws://host:8080/ws?room=<id>`. Anyone with the room id joins the same session (no account needed; sync rooms are separate from accounts).

The room holds one timeline `{ playing, posMs, at }` where `at` is the **server** clock. Live position is `posMs + (serverNow - at)` while playing. Devices get a message only when someone plays, pauses, seeks or skips, then work out the position locally, so traffic stays tiny.

Server to client: `hello` (full snapshot on connect), `state` (after every change; `s.v` increases each time, ignore anything older), `presence`, `pong`, `error`.
Client to server: `{"t":"ping","c":<local ms>}` for clock offset, and `{"t":"cmd","op":...}` with `play` (optional `track`, `posMs`), `pause`, `seek`, `next`, `prev`, `ended` (`id`), `queue.add`, `queue.remove`, `queue.clear`.

```js
const ws = new WebSocket(`wss://api.example.com/ws?room=${room}`);
let offset = 0, state;                                     // offset = serverClock - localClock
const livePos = () => state.playing ? state.posMs + (Date.now() + offset - state.at) : state.posMs;
ws.onmessage = e => {
  const m = JSON.parse(e.data);
  if ((m.t === 'hello' || m.t === 'state') && m.s.v >= (state?.v ?? -1)) { state = m.s; offset = m.now - Date.now(); applyToPlayer(state, livePos()); }
  if (m.t === 'pong') offset = m.s + (Date.now() - m.c) / 2 - Date.now();
};
setInterval(() => ws.send(JSON.stringify({ t: 'ping', c: Date.now() })), 10_000);
audio.onended = () => ws.send(JSON.stringify({ t: 'cmd', op: 'ended', id: current.id }));   // every device may send it; the queue advances once
```

On disconnect, reconnect with backoff and apply the `hello` snapshot. A 1001 close means the server is restarting.

## Built to keep running

| Risk over weeks and months | What handles it |
|---|---|
| Many users ask for the same thing | Request coalescing: one upstream call per distinct request. LRU cache with per-type TTLs. `Cache-Control` headers let a CDN absorb more |
| Cache entry expires | Stale-while-revalidate: the old value is served instantly and refreshed in the background. Kept 6 hours, so a provider outage hides behind it |
| Audius rate limit (free tier: 10 req/s) | Outbound throttle at 8/s that queues callers (max 2 s wait) instead of triggering 429s |
| An Audius host dies | Hosts are discovered from `api.audius.co`, refreshed every 30 min. A failing host is benched for 60 s and the call moves to the next one |
| Provider outage | Separate lane per provider (own concurrency cap, queue, circuit breaker): lyrics trouble never blocks music. Breaker opens after 8 failures in a row or a failing share of recent calls, fails fast, probes again after 5 s |
| Slow or hung provider | One timeout covers connect, headers and body. Responses are size-capped. One retry with jitter |
| Someone scans random ids | Missing ids are remembered in their own small cache, so they cannot drain the upstream limit or evict real entries |
| Abusive client | Token bucket per IP (HTTP and WebSocket connects), per-socket message limit, per-IP socket cap, message size caps, id/query validation |
| Server overloaded | Event-loop lag monitor sheds `/api` with `503 + Retry-After` before the process stalls. Queued work is refused after 3 s, not held for ever |
| Slow phone on the sync socket | Terminated when its send buffer passes 1 MB |
| Memory leak (any cause) | Every table is bounded (cache, rate limiters, rooms, queues). If memory stays above `MAX_RSS_MB` the cache is dropped, and if it stays high the process drains and exits so the supervisor starts a fresh one |
| Log flood during an outage | Repeating warnings collapse to one line per 10 s with a `suppressed` count. Counters in `/metrics` still see every event |
| Deploys | `SIGTERM`: stop accepting, answer in-flight requests with `Connection: close`, close sockets with 1001 so clients reconnect and resync, exit within 10 s. `/ready` goes 503 while draining |
| Unexpected exception | Unhandled rejections are logged and ignored. An uncaught exception drains and exits for the supervisor to restart |

`Dockerfile` and `docker-compose.yml` are included: `restart: unless-stopped`, a health check, a 512 MB limit with the V8 heap capped below it, a read-only filesystem and rotated logs. Behind a reverse proxy, set `TRUST_PROXY` to the number of proxies so rate limiting sees real client IPs, and keep `KEEPALIVE_TIMEOUT_MS` above the proxy's idle timeout.

## Run checks

```bash
npm test
npm run soak
```

`npm test` runs the automated test suite. `npm run soak` runs a longer load and failure simulation against mock Audius and LRCLIB services. To choose its duration, use `npm run soak -- --seconds=420`.

For the optional browser flow check, run `node scripts/e2e.cjs [screenshotDir]`; it requires Playwright to be installed separately.

## Limits you should know

- **Capacity of uncached requests is the outbound limit.** At 8 requests per second that is about 700,000 distinct lookups a day. Cache hits are unlimited. If your catalogue is large, raise the TTLs, or get a free Audius key (`AUDIUS_BEARER_TOKEN`) and raise `AUDIUS_RATE_PER_SEC`.
- **A restart empties the cache.** The first minute after a restart under heavy load will refuse some uncached requests (503 with `Retry-After`) while it refills. Frontends should retry with backoff.
- **Sync rooms live in one process's memory.** They are lost on restart and are not shared between server instances. A multi-instance deployment needs sticky routing by room id or shared storage behind `SyncHub`.
- **Third-party availability varies.** Audius and LRCLIB can be slow, unavailable, or change their limits. Caching and retries soften some failures but cannot guarantee that every search, stream URL, or lyric will be available.
- **A soak run is not a long-term guarantee.** The mock-provider soak script can check behavior under a chosen load, but your deployment needs its own monitoring over time.
