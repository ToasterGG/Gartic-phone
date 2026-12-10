# Gartic Phone — Online & Offline Single-File Edition

Based on [`ReginaSchrattmaier97/GarticPhone`](https://github.com/ReginaSchrattmaier97/GarticPhone) by **Julia Hainz** and **Regina Schrattmaier** (2021). Unofficial adaptation; avatar art by **Freepik** from **Flaticon** (as bundled and credited upstream).

## Files

- **`gartic-phone.html`** — the complete browser game (client + UI + bots + avatars + online networking in one file, ~576 KB). Solo + bots and Pass & play work offline with **zero network requests**.
- **`relay-server.mjs`** *(optional)* — zero-dependency Node static host + private MQTT 3.1.1-over-WebSocket relay at `/mqtt`. Needed only if you want clickable `https://…/#room=CODE` invite links, same-origin preview play, or your own relay instead of public brokers.
- **`gp-build/`** — build sources (`template.html`, `01-core.js` … `04-app.js`, `05-net.js`, `06-online.js`, `assets/`, `build.py`) and Playwright test suites.

## Play online right now (no server setup)

1. Send everyone the same **`gartic-phone.html`** (or host it on any static HTTPS host / run `relay-server.mjs`).
2. Each player opens it → sets a display name & avatar → picks **Online**.
3. One player clicks **Create online room** and shares the **6-character room code** (or **Copy invite link** when hosted over HTTP/HTTPS).
4. Friends choose **Online**, enter the code, and click **Join** (`#room=CODE` links prefill the code; click **Join** to connect).
5. The host can add doodle bots (2–8 total seats), choose timer / rounds / prompt flavour / bot drift, remove players, and click **Start game**.

## Optional: host with clickable invites & a private relay

Requires Node 18+ (no `npm install`):

```bash
node relay-server.mjs            # http://localhost:8787  ·  ws://<host>:8787/mqtt
PORT=3000 node relay-server.mjs  # binds 0.0.0.0:3000 (containers / Arena live preview)
```

- **LAN:** share `http://<your-LAN-IP>:8787/`.
- **Internet:** put it behind an HTTPS reverse proxy (Caddy, nginx, Cloudflare Tunnel, Render/Fly/Railway, etc.) forwarding WebSocket upgrades for `/mqtt`. Players then open `https://your-domain/`, and **Auto** uses same-origin `wss://your-domain/mqtt` first. Custom-relay invite links carry `&r=<encoded wss URL>` so `file://` players can join the same relay too.
- **Origin policy:** same-host origins, `localhost`, `{port}-{sandbox}.e2b.app` previews, and `Origin: null` (`file://` / sandboxed previews) are accepted; unrelated web origins get `403`. Set `GP_ALLOW_ANY_ORIGIN=1` only if you intentionally run an open relay.
- **Custom broker:** under **Online → Relay & privacy**, paste any `wss://…` (or `ws://…` from non-HTTPS pages) MQTT 3.1.1 WebSocket endpoint that permits anonymous connect/subscribe/publish (username/password auth is not currently sent). `relay-server.mjs` is the simplest private option.

## How online play works

- **Loop:** everyone writes an opening prompt at once; each round every book moves one seat clockwise (`players[(book + round - 1) % N]`), alternating draw / describe. Each device shows only the previous step passed to it.
- **Pacing:** when every seat submits, books pass after a short handoff animation — no waiting out the clock. With a timer (30/45/60/90s), all clients follow the **host's clock**; menus and tab switches don't secretly pause only your clock. The host can **Pause for all** / **Resume for all** from the in-game menu.
- **Timeout & drafts:** text and canvas actions checkpoint periodically, on tab hide, and near 0:00. At timeout, your latest work is sent; if a browser dies at 0:00, the host uses its last checkpoint (empty turns get the same late-prompt / blank-page `Time!` treatment as offline play).
- **Dropouts & reloads:** guests who reload automatically rejoin their seat and restore their current prompt and checkpointed draft. If a player stays away mid-game, a short reconnect grace applies and then a **Stand-in** doodle/caption keeps the chain moving (so relaxed no-timer games never deadlock). Reloading the **host** restores the authoritative room from `sessionStorage`, resumes bots and deadlines, and re-syncs guests.
- **Recap:** every player receives the same validated chains and renders drawings locally — animated step-by-step reveal, stroke replay, PNG download, and each device's own **Saved albums** all work online. The host can **Play again** in the same room or return everyone to the **Room lobby**.
- **Room lifecycle:** new players can join while the room is in the lobby (up to 8 seats); seated players can rejoin mid-game or during recap with their session token. If the host closes the room, everyone is notified and returned home (finished recaps already saved locally stay saved).

## Transport, privacy & limits

The upstream Angular app imports a gitignored `firebase.config`, and its old EU Realtime Database rejects anonymous access (`401`), so this edition uses its own transport:

- **Host-authoritative P2P star:** guests exchange WebRTC SDP via MQTT-over-WebSockets, then send gameplay over ordered, DTLS-encrypted **WebRTC DataChannels** to the host (STUN: `stun.l.google.com` / `stun1.l.google.com`).
- **Automatic relay fallback:** no TURN server is bundled; if symmetric NAT / firewall policy blocks P2P, traffic transparently uses the MQTT relay path. Large drawings/recaps are chunked (`11k` chars over MQTT, `30k` over DataChannel) and reassembled with size/time caps.
- **Default relays:** **Auto** tries same-origin `/mqtt` (when present), then `wss://broker.emqx.io:8084/mqtt` and `wss://broker.hivemq.com:8884/mqtt`. These are shared, best-effort public brokers; self-host `relay-server.mjs` for controlled availability.
- **Encryption:** where Web Crypto is available (HTTPS, `localhost`, `file://`, and sandboxed iframes under secure parents), join packets use an AES-GCM key derived via PBKDF2 from the room code, and post-join relay traffic uses per-player **HKDF-derived pairwise AES-GCM keys** so other guests cannot read or forge another player's relay messages. A 6-character code (~30 bits) is a casual party-room secret, not a high-assurance credential; brokers can still see connection metadata/timing. In non-secure contexts without `crypto.subtle`, the UI warns that relay packets aren't AES-encrypted (P2P DataChannels still use DTLS).
- **Validation:** display names ≤16 chars and prompts/captions ≤140 chars, control characters stripped, all HTML escaped; peers never send `<img>`/data-URL markup — drawings travel only as canvas actions (`s`/`p`/`f`/`clear`) with clamped coordinates, hex colours, widths, point/action budgets, pre-`clear` history dropped, per-peer rate limits, and ≤8-player capacity enforced by the host.

## Rebuild & test

```bash
python3 gp-build/build.py
node --check gp-build/combined-check.js

# With relay-server.mjs running on :8787:
python3 gp-build/test_all.py            # offline pass&play / timers / tools / sandbox / mobile + zero-network check
python3 gp-build/test_six.py            # 6-round mixed humans + bots, PNG export, album persistence
python3 gp-build/check_bots.py          # all 48 starter bot scenes parse & render (0 mismatches)
python3 gp-build/test_online.py         # 3 browsers + bot: P2P, rotation, XSS, recap equality, play-again, host/guest reload, timeout draft save
python3 gp-build/test_online_edge.py    # relay-only chunking, sanitization, rate limits, host pause, room close, away stand-in, full/kick/not-found, mobile, relaxed host reload + lobby sync
python3 gp-build/test_online_public.py  # live EMQX Auto (file:// + opaque sandbox) & HiveMQ relay-only + relay origin gate (needs internet)
```

Playwright tests use Chromium at `/opt/playwright/browsers/chromium-1243/chrome-linux64/chrome` in this workspace (`CHROME` constant in the online test scripts).
