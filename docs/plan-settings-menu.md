# Settings menu — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A hidden settings panel that lets anyone switch every behaviour added this session back to its original form, plus a few new options, each with a plain-language ⓘ explanation.

**Architecture:** Same single page `public/index.html`. One `DEFAULTS` object + one live `S` object (saved in localStorage key `settings`); one `OPTS` list describes every option and the panel is built from it with native `<select>`, `<input type=range>`, `<input type=checkbox>`. `applySettings()` pushes `S` into CSS/classes; render code reads `S.x` directly. No new files, no dependencies.

**Tech Stack:** Plain HTML/CSS/JS.

**Spec:** Approved in chat on 2026-12-05:
- Panel hidden until **S** is pressed or the mouse moves; slides in from the right as a small dim panel; closes on **Esc** or after **10 s** with no input. Not inside the drifting `#box`.
- Every option defaults to the current behaviour; the original behaviour is selectable. "Reset to defaults" button.
- A ⓘ next to every option; hover or click shows a one-line explanation under it.
- Settings persist (localStorage) and apply in the real view and in `?demo` modes.

| key | label | type / range | default | ⓘ text (exact copy) |
|---|---|---|---|---|
| **SCREEN CARE** |||||
| `move` | Movement | `crawl` "Pixel crawl" / `glide` "Smooth glide" | `crawl` | Pixel crawl keeps text sharp. Smooth glide looks softer but the text can shimmer. Both protect against burn-in. |
| `speed` | Movement speed | range 2–60, step 1, "px/s" | 10 | How fast the block wanders, in screen pixels per second. Slower is calmer; faster spreads wear more evenly. |
| `smooth` | Text smoothing | `grey` "Grey (OLED)" / `cleartype` "ClearType (LCD)" | `grey` | OLED screens show coloured edges with ClearType. Grey smoothing avoids that. Pick ClearType on a regular LCD. |
| `awake` | Keep screen awake | `full` "Only in full screen" / `always` "Always" / `never` "Never" | `full` | Stops Windows from dimming or sleeping the screen while this is open. Full screen is F11. Never lets Windows sleep on its normal timer. |
| `hidePointer` | Hide mouse pointer | checkbox | true | Hides the pointer over this window so it doesn't sit still on the screen. It comes back while this menu is open. |
| **LOOK** |||||
| `size` | Text size | range 80–150, step 10, "%" | 100 | Makes everything in the moving block bigger or smaller. |
| `bright` | Brightness | range 40–100, step 5, "%" | 100 | Dimmer text wears an OLED screen more slowly. 100% is the normal brightness. |
| `clock` | Clock | `system` "System" / `12` "12-hour" / `24` "24-hour" | `system` | System follows your Windows time format. |
| **DOWNLOADING** |||||
| `rows` | Torrents shown | range 3–15, step 1 | 8 | How many downloads are listed. The rest are counted as "+N more". |
| `graph` | Speed graph | checkbox | true | The line showing download speed over the last 10 minutes. |
| `detail` | Size and peers | checkbox | true | Shows how much is downloaded out of the total size, and how many other computers (peers) you're connected to, for each torrent. |
| **WHEN IDLE** |||||
| `idle` | When nothing downloads | `stats` "Seeding stats" / `clock` "Big clock" / `black` "Nothing (black)" | `stats` | Seeding stats show what you're sharing back. Big clock is the original look. Nothing leaves the screen fully black. |
| `peers` | Show peers | checkbox | true | Peers are other people's computers downloading from you. Shows their country and app, never their address. |
| `peersPer` | Peers per torrent | range 1–10, step 1 | 5 | How many peers to list under each torrent, fastest first. |
| `peersTop` | Torrents with peers | range 1–5, step 1 | 3 | How many of your busiest torrents list their peers. Each one asks qBittorrent for more data every 2 seconds. |
| `upGraph` | Upload graph | checkbox | true | The line showing upload speed over the last 10 minutes. |
| `remember` | Remember graphs | checkbox | true | Keeps the last 10 minutes of graphs when you reload (F5) or reopen the window. |

Panel title "Settings", a dim hint line "S or move the mouse to open · Esc to close", and a "Reset to defaults" button at the bottom. Range controls show their current value + unit next to the label.

**Original behaviours to restore (from git history):**
- Smooth glide = the box drawn at its exact (fractional) position each frame instead of rounded to whole device pixels.
- Big clock (commit 02c7e7a): `#ctime` 88px weight 200 `#5a5a5a` letter-spacing -2px line-height 1; `#cdate` 14px `#3a3a3a` margin-top 10px (`weekday long, day numeric, month long`); `#cnote` "All downloads done" 12px `#3a3a3a` margin-top 4px.

## Global Constraints
- Background `#000`; no text brighter than `#8c8c8c`, panel included; the panel is not visible unless opened.
- `#box` keeps drifting with every setting combination; snap-on-growth (`settle()`) keeps working.
- All API strings rendered with `textContent` only; no IPs/ports in the DOM.
- `?demo`, `?demo=idle`, `?demo=stalled`, `?demo=403`, `?demo=down` keep working. `selfCheck()` runs its existing asserts against `DEFAULTS` (temporarily `Object.assign(S, DEFAULTS)` at its start, restore the user's `S` at its end), so a saved setting never fails a check.
- `selfCheck()` must leave `localStorage.settings` byte-identical (demo shares its origin with the real view): it never calls the saving path, or it restores the stored string afterwards. Assert: the string read at the start of selfCheck `===` the string at its end.
- The box must fit the window in **both** directions with every setting combination (e.g. 15 rows at 150%, or 5 torrents × 10 peers). One fit rule, in one place: `settle()` sets `#inner` zoom to `S.size/100`, measures, and if the box is taller than `innerHeight` lowers the zoom to fit (`zoom × innerHeight / height`, floored to 0.01).
- Changing a setting never calls `tick()` (a slider drag fires many events; each tick adds a graph sample and live fetches). CSS-type settings apply at once via `applySettings()`; the rest show on the next 2 s poll.
- `speedHistory` persistence stays disabled in demo modes. Settings themselves are saved in all modes.
- Settings code (DEFAULTS, S, loadSettings) sits before the persistence block and before `selfCheck()` runs.

## Review Focus
- localStorage `settings` is corrupt JSON, has unknown keys, wrong types or out-of-range numbers (hand-edited, or from an older version) → page loads with those values replaced by defaults/clamped, never throws. (Task 1 asserts.)
- Text size 150% in a small window → the box still fits and keeps drifting; no part stuck off-screen. (Task 2 assert.)
- Switching idle mode / peers off while idle → the extra API calls stop (no maindata/torrentPeers fetches when not shown). (Task 3, network check.)
- Mouse jitter while full screen → panel opens, then closes itself after 10 s; pointer hidden again afterwards.
- Keep awake = Never while a lock is held → lock is released immediately, not at the next resize.

---

### Task 1: Settings store, panel, screen-care options

**Files:**
- Modify: `public/index.html` (CSS for `#menu`, markup after `#box`, settings code near the top of the script, `frame()`, `syncWakeLock()`, `selfCheck()`)

**Interfaces:**
- Produces: `const DEFAULTS` (all 17 keys from the table), `const S` (live settings), `const OPTS` (array of `{ key, group, label, info, choices?: [[value, text]...], min?, max?, step?, unit? }`, booleans = checkbox), `loadSettings(json: string|null) -> object` (pure: merge over DEFAULTS, drop unknown keys, wrong type → default, numbers clamped to min/max and rounded to step, choices must be in the list), `applySettings()` (idempotent; later tasks add lines), `resetSettings()`, `wantAwake(full: boolean) -> boolean`.
- On any panel change: `S[key] = value; localStorage.setItem('settings', JSON.stringify(S)); applySettings();` (no `tick()`, see Global Constraints).

- [ ] **Step 1:** Add selfCheck asserts:
  - `loadSettings('{oops')` deep-equals `DEFAULTS`; `loadSettings(null)` too.
  - `const L = loadSettings('{"speed":999,"move":"zzz","bogus":1,"hidePointer":"yes","rows":"4"}')` → `L.speed === 60 && L.move === 'crawl' && !('bogus' in L) && L.hidePointer === true && L.rows === 8`.
  - `document.querySelectorAll('#menu [data-key]').length === OPTS.length && OPTS.length === 17`, and every option row contains a ⓘ element with its `info` text.
  - With `S.awake` set to `'full'`/`'always'`/`'never'`: `wantAwake(true)` → true/true/false; `wantAwake(false)` → false/true/false.
  - After `S.speed = 33; resetSettings()` → every key of `S` equals `DEFAULTS`.
  - `localStorage.getItem('settings')` at the end of selfCheck `===` its value at the start.
- [ ] **Step 2:** Reload `http://localhost:8099/?demo`, confirm the asserts fail (ReferenceError counts).
- [ ] **Step 3:** Implement:
  - All 17 options in `OPTS` with the exact labels, choices and ⓘ copy from the table, grouped under the four group headings.
  - Panel `#menu`: `position: fixed`, right side, full height, ~300px wide, `#000` background, 1px `#1a1a1a` left border, 12–13px text `#6b6b6b`, headings `#4f4f4f` uppercase 10px, scrolls if taller than the window; off-screen via `transform: translateX(100%)` with a short transition; class `open` slides it in. ⓘ: click toggles the explanation line under the option; hovering the ⓘ shows it too.
  - Open on `keydown` S/s (toggle; call `preventDefault()` so a focused `<select>` doesn't type-ahead) and on `mousemove` **only when `screenX`/`screenY` changed since the last event** (Chromium can fire mousemove when the drifting box moves under a parked pointer); close on Esc and 10 s after the last key/real mouse move/input event. While open, the pointer is visible.
  - Wiring: `move` — in `frame()` use `fx/fy` directly instead of `Math.round` when `glide`; `speed` — `SPEED = S.speed`; `smooth` — `box.style.willChange = S.smooth === 'grey' ? 'transform' : 'auto'`; `awake` — `syncWakeLock()` takes/keeps the lock only when `wantAwake(full)` and is called from `applySettings()`; `hidePointer` — `cursor: none` moves from `html, body` to a body class toggled by `applySettings()`.
- [ ] **Step 4:** Reload `?demo`: no failed asserts in the console; open the panel (press S), screenshot it; set Movement speed 60 → box visibly moves faster; reload → setting kept; Reset → back to 10; panel closes by itself after 10 s.
- [ ] **Step 5:** Commit `Add settings menu with screen-care options`.

### Task 2: Look and downloading options

**Files:**
- Modify: `public/index.html` (wrap `#box` children in `<div id="inner">`, CSS, `applySettings()`, `tickClock()`, `render()`, `drift()`/`settle()`, `selfCheck()`)

**Interfaces:**
- Consumes: `S`, `DEFAULTS`, `applySettings()` from Task 1.

- [ ] **Step 1:** Add selfCheck asserts (each sets the setting, checks, then restores DEFAULTS):
  - `S.rows = 3`, render the existing 12-torrent fixture → `list.children.length === 3 && $('more').textContent === '+9 more'`.
  - `S.detail = false`, render the fixture → first row's `.meta` text contains neither `' / '` nor `'peers'`, and still contains `'%'`.
  - Clock format is a pure helper `fmtTime(d: Date) -> string` used by `tickClock()`: with `S.clock = '24'`, `fmtTime(new Date(2026, 0, 1, 0, 5))` === `'00:05'`; with `S.clock = '12'` it matches `/12:05\s?AM/i`.
  - `S.size = 150; S.rows = 15`, render a 15-torrent fixture, `settle()` → `box.getBoundingClientRect().width <= innerWidth && box.getBoundingClientRect().height <= innerHeight`.
- [ ] **Step 2:** Reload `?demo`, confirm failure.
- [ ] **Step 3:** Implement:
  - `size`: CSS `zoom` on `#inner` (not on `#box`, so the moving transform stays in whole device pixels); `#box` width becomes `min(560px × zoom, 88vw)`. Zoom is set by the fit rule in `settle()` (Global Constraints). `drift()` and `settle()` measure with `box.getBoundingClientRect()` (zoom-aware) instead of `offsetWidth/offsetHeight`; changing size calls `settle()` then `snap()`.
  - `bright`: `#inner` opacity `S.bright/100`.
  - `clock`: `fmtTime(d)` = `d.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit', hourCycle })` with `hourCycle` `undefined` / `'h12'` / `'h23'` for system / 12 / 24 (do **not** pass `hour12`, it overrides `hourCycle`). Used by the idle clock line now and the big clock in Task 3.
  - `rows` replaces `MAX_ROWS`; `graph` hides `#graph` via a `#box` class; `detail` off → row meta is `${pct}% · ${speed} · ${eta}` (+ state tag).
- [ ] **Step 4:** Reload `?demo`: asserts pass; screenshot at 150% and at 40% brightness; commit `Settings: text size, brightness, clock format, downloading options`.

### Task 3: Idle options

**Files:**
- Modify: `public/index.html` (big-clock markup/CSS, `setIdle()`/`tickClock()`, `peerLines()`, `tickBody()`, persistence block, `applySettings()`, `selfCheck()`)

**Interfaces:**
- Consumes: `S`, `applySettings()`; `renderStats(ss, torrents, peersByHash)` and `peerLines(peers)` existing.

- [ ] **Step 1:** Add selfCheck asserts (restore DEFAULTS after each):
  - `S.peersPer = 2`, `renderStats({}, T, { h: fp })` with the existing fixture → 2 peer lines; `S.peers = false` → 0 peer lines.
  - With the box idle (`render([])`): `S.idle = 'clock'; applySettings()` → `$('bigclock').offsetParent !== null && $('stats').offsetParent === null`; `S.idle = 'black'` → both `offsetParent === null`; `S.idle = 'stats'` → `$('stats').offsetParent !== null`.
  - `S.upGraph = false; applySettings()` (idle, stats) → `$('ugraph').offsetParent === null`.
- [ ] **Step 2:** Reload `?demo`, confirm failure.
- [ ] **Step 3:** Implement:
  - `#bigclock` (`#ctime`, `#cdate`, `#cnote` "All downloads done") inside `#inner`, styles exactly as in the spec's "Original behaviours"; `tickClock()` fills it too, using the `clock` setting.
  - `idle`: classes on `#box` choose which idle panel shows (`stats` / `bigclock` / none). In `tickBody()` live mode, fetch maindata only when `S.idle === 'stats'`, and torrentPeers only when also `S.peers`.
  - `peersPer` replaces the `slice(0, 5)` in `peerLines`; `peersTop` replaces the `slice(0, 3)` in `tickBody`; `upGraph` hides `#ugraph`.
  - `remember`: restore on load and save on `pagehide` only when `S.remember`; when off, `pagehide` removes the `speedHistory` key.
- [ ] **Step 4:** Reload `?demo=idle`: asserts pass; screenshots of Big clock and Nothing modes; live page (`http://127.0.0.1:8080`, while idle) with idle = Big clock shows no `sync/maindata` requests in the network log; commit `Settings: idle screen options`.

### Final live check (controller, after the final review)
- Real Edge app window on `http://127.0.0.1:8080`: park the pointer over the drifting box for 30 s → panel stays closed.
- Fringe measurement (`edge-fringe.ps1`, fresh profile): run once as-is (grey, expect ≈0% tinted), once with `localStorage.settings = '{"smooth":"cleartype"}'` seeded via `?demo=idle` first (expect many tinted pixels), and note whether brightness < 100% forces grey anyway.
- Manuel tries the menu on the real screen and asks for adjustments.
