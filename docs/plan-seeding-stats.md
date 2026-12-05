# Seeding stats idle screen — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** When nothing is downloading, the monitor shows how Manuel contributes back: all-time ratio / upload / download, an upload-speed graph, what he's seeding, and the peers he's uploading to right now.

**Architecture:** Same single page `public/index.html` (served by qBittorrent's alternative WebUI, polls every 2 s via `tick()` → `render(torrents)`). Idle extras come from two more same-origin API calls made only while idle. No new files, no dependencies, no external requests.

**Tech Stack:** Plain HTML/CSS/JS, inline SVG.

**Spec:** Approved in chat on 2026-12-05:
```
 21:47 · Thursday, December 5                     ← clock, one small line
 1.51  share ratio
 ↑ 1.60 TB uploaded  ·  ↓ 1.05 TB downloaded
 ▁▂▃▅▆▅▆▇▆▅  upload speed, last 10 min (different dim colour, persisted across F5)
 Seeding now · ↑ 2.6 MB/s to 12 peers
 Grand Theft Auto VI (…)        2.6 MB/s · 106 GB sent · ratio 0.72
    Italy · qBittorrent 5.1 · 420 KB/s · they have 43%
 Bloodborne                     idle · 3.4 GB sent · ratio 0.24
```
- Idle = no unfinished torrents (unchanged). Downloading screen unchanged.
- Peers: only those with `up_speed > 0`, top 5 per torrent by up_speed: country · client · speed · their progress. **Never show IP addresses or ports.**
- Clock shrinks to one line at the top of the idle screen.

**API facts (verified against Manuel's qBittorrent 5.3):**
- `GET api/v2/sync/maindata?rid=0` → `.server_state` has `alltime_ul`, `alltime_dl` (bytes), `global_ratio` (string, e.g. "1.51"), `up_info_speed` (bytes/s).
- `GET api/v2/torrents/info` (already polled) → per torrent `upspeed`, `uploaded`, `ratio`, `state`, `num_leechs`, `hash`, `name`, `progress`.
- `GET api/v2/sync/torrentPeers?hash=<hash>&rid=0` → `.peers` is an object keyed by "ip:port"; each value has `country`, `client`, `up_speed`, `progress` (0–1) among others.
- Seeding states: `uploading`, `stalledUP`, `forcedUP`, `queuedUP`, `checkingUP`. `stoppedUP` = stopped, not seeding.

## Global Constraints
- Background `#000`; text never brighter than `#8c8c8c`; no static bright chrome.
- Everything lives inside the drifting `#box` (40 s glide, continuous; snap-on-growth logic in `render()` must keep working).
- All API strings (torrent names, peer country, peer client) rendered with `textContent` only; no IPs/ports anywhere in the DOM.
- `?demo`, `?demo=idle`, `?demo=stalled`, `?demo=403`, `?demo=down` keep working; `?demo=idle` must exercise every new field (fake server_state, fake seeding torrents, fake peers).
- Persistence in localStorage stays disabled in demo modes.
- Row-ish lists stay bounded (seeding torrents max 5 shown, peers max 5 per torrent, peers fetched for at most 3 torrents) so the box fits on screen and keeps drifting.

## Review Focus
- `global_ratio` arrives as a string; `alltime_*` can be 0 on a fresh install → no NaN/Infinity.
- maindata or torrentPeers request fails while torrents/info succeeded → keep last stats, never flip to the error screen.
- Seeding torrent list empty (everything stopped) → "Not seeding right now", stats still shown.
- Idle → downloading → idle: idle-only requests stop while downloading; no stale peers rows left behind.
- Peer client/country empty strings → show "—" / "unknown", not blank separators.

---

### Task 1: Idle stats panel + seeding list

**Files:**
- Modify: `public/index.html` (#clock markup/CSS → idle panel, `tick()`, new `renderStats`, `fake` data, `selfCheck`)

**Interfaces:**
- Produces: `renderStats(serverState: object, torrents: object[], peersByHash: object)` — fills the idle panel; `peersByHash` maps torrent hash → `.peers` object (Task 1 passes `{}` and ignores it). `fmtSize` extended with TB (≥ 2^40 → "1.60 TB", 2 decimals for TB).
- Produces: seeding row element per torrent with a child container `.peers` (empty in Task 1) that Task 2 fills.

- [ ] **Step 1:** Add selfCheck asserts: `fmtSize(1.6 * 2**40) === '1.60 TB'`; after `renderStats({alltime_ul: 0, alltime_dl: 0, global_ratio: '0'}, [], {})` the panel text contains no "NaN"/"Infinity" and contains "Not seeding right now".
- [ ] **Step 2:** Reload `?demo`, confirm failure (ReferenceError counts).
- [ ] **Step 3:** Implement: idle panel = clock line (`HH:MM · Weekday, Month D`, 14px dim) + ratio (52px weight 200, `#8c8c8c`) with "share ratio" label + all-time line + "Seeding now · ↑ X to N peers" (N = sum of `num_leechs` of torrents with upspeed > 0) + up to 5 seeding torrents sorted by upspeed desc: name (ellipsis) and meta `2.6 MB/s · 106 GB sent · ratio 0.72` (or `idle · …` when upspeed 0). In `tick()` (live mode) after `render()`, if idle, fetch maindata and call `renderStats`; on failure keep previous content. In `?demo=idle`, call `renderStats` with fake server_state (alltime_ul 1.755e12, alltime_dl 1.16e12, global_ratio "1.51") and fake completed torrents (one uploading, one stalledUP, one stoppedUP).
- [ ] **Step 4:** Reload `?demo=idle`: asserts pass; screenshot shows panel; `?demo` (downloading) unchanged; commit.

### Task 2: Peers under active seeding torrents

**Files:**
- Modify: `public/index.html` (`tick()` peers fetch, `renderStats` peers part, fake peers)

**Interfaces:**
- Consumes: `renderStats(serverState, torrents, peersByHash)`, the `.peers` container in each seeding row (Task 1).

- [ ] **Step 1:** Add selfCheck asserts: rendering a seeding torrent with 7 peers having up_speed > 0 plus 2 with up_speed 0 shows exactly 5 peer lines, highest speed first; a peer with empty `client` and `country` renders "unknown" placeholders; no rendered text matches an IPv4 pattern `/\d+\.\d+\.\d+\.\d+/`.
- [ ] **Step 2:** Reload `?demo`, confirm failure.
- [ ] **Step 3:** Implement: in live idle mode fetch `sync/torrentPeers?hash=…&rid=0` for up to 3 seeding torrents with upspeed > 0, build `peersByHash`, pass to `renderStats`. Peer line: `Italy · qBittorrent 5.1 · 420 KB/s · they have 43%`, 12px dim, indented. Fake peers for `?demo=idle` (include an empty-client one and an `up_speed: 0` one). Failed peer fetch → that torrent shows no peer lines, nothing else changes.
- [ ] **Step 4:** Reload `?demo=idle`: asserts pass; screenshot; commit.

### Task 3: Upload speed graph + persistence

**Files:**
- Modify: `public/index.html` (graph code, idle panel markup, persistence block, `render()`)

**Interfaces:**
- Produces: `upHistory: number[]` (max 300), `pushUpSample(bytesPerSec)`; `drawGraph` generalised to draw a given history into given path elements so both graphs share one function.

- [ ] **Step 1:** Add selfCheck asserts: `pushUpSample` caps at 300; drawing the up graph with `[0]` gives no NaN; download graph asserts still pass (save/restore both histories).
- [ ] **Step 2:** Reload `?demo`, confirm failure.
- [ ] **Step 3:** Implement: every `render()` pushes total `upspeed` of all torrents into `upHistory` (both modes, so the graph is continuous). Idle panel shows the up graph (same size as the download graph, stroke a dim violet `#6a5fa8`, fill same colour at .08) under the all-time line. Persistence: save `{t, h, u}` and restore `u` with the same 10-minute trimming as `h`; old saved data without `u` must still restore `h`.
- [ ] **Step 4:** Reload `?demo=idle` after ~20 s: line moves; asserts pass; commit.

(Final: Manuel checks the real screen and asks for adjustments.)
