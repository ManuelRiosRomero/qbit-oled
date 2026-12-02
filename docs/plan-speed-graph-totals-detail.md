# Speed graph, totals, per-torrent detail, ambient idle — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make the OLED download monitor feel polished and work as an ambient screen: speed graph, totals line, richer per-torrent detail, and a clock when idle.

**Architecture:** Everything stays in the single page `public/index.html` served by qBittorrent's "alternative WebUI". It polls `/api/v2/torrents/info` every 2 s; new features are derived from that same response. No new files, no dependencies, no external requests.

**Tech Stack:** Plain HTML/CSS/JS, inline SVG.

**Spec:** Approved in chat on 2026-12-02 (ideas 1, 2, 4 + "polished and ambient"):
1. Speed graph — dim teal line + faint fill, ~40 px tall, list width, total speed sampled every 2 s, last 10 min, resets on reload.
2. Totals line — `N in progress · X GB to go · ~Y min left`; X = sum of `amount_left` of unfinished torrents; Y = X / total speed, "—" when speed is 0.
3. Per-torrent meta — `42.0% · 2.5 / 6.0 GB · 6.2 MB/s · 10m left · 34 peers`; peers = `num_seeds + num_leechs`.
4. (My call, from "ambient screen") Idle state = large thin drifting clock + date instead of near-black "All done".

## Global Constraints
- Background `#000`; text never brighter than `#8c8c8c`; no static bright chrome.
- Whole `#box` keeps drifting (60 s interval, 40 s transition, re-drift on resize).
- Torrent names rendered with `textContent` only (untrusted).
- `?demo`, `?demo=idle`, `?demo=403`, `?demo=down` must keep working and exercise every new field.

## Review Focus
- Speed 0 with data left (all stalled) → totals show "—", not "Infinity".
- Graph with 1 sample (just opened) → no NaN in SVG path; flat line is fine.
- All-zero history → graph doesn't divide by 0 (scale max floor of 1).
- Torrent with `size` 0 (magnet still fetching metadata) → size shows "—", no "0 B / 0 B".
- Idle → active transition → clock hides, list + graph return without reload.

---

### Task 1: Formatting helpers + per-torrent detail + totals line

**Files:**
- Modify: `public/index.html` (script: `fmtSpeed`, `render`, `fake` data)

**Interfaces:**
- Produces: `fmtSize(bytes: number) -> string` ("—" for 0, else "812 MB" / "2.5 GB", 1 decimal for GB); `selfCheck()` run only in `?demo`.

- [ ] **Step 1:** Add `selfCheck()` with `console.assert`s:
  `fmtSize(0)==='—'`, `fmtSize(812*2**20)==='812 MB'`, `fmtSize(2.5*2**30)==='2.5 GB'`, `fmtEta(8640000)==='—'`, `fmtEta(600)==='10m left'`.
- [ ] **Step 2:** Open `?demo` in preview, confirm console shows assertion failures (helpers missing).
- [ ] **Step 3:** Implement `fmtSize`; extend meta line to spec format; add totals to `#sub` (`fmtEta(Math.round(left/total))` when total>0 else "—"). Add `size`, `amount_left`, `num_seeds`, `num_leechs` to every `fake` entry (one with `size: 0`, `state: 'metaDL'`).
- [ ] **Step 4:** Reload `?demo`: no assertion errors; screenshot shows new meta + totals; stalled-only case shows "—".

### Task 2: Speed graph

**Files:**
- Modify: `public/index.html` (markup: `<svg id="graph">` between `#sub` and `#list`; CSS; script)

**Interfaces:**
- Produces: `history: number[]` (max 300 = 10 min / 2 s), `drawGraph()`.

- [ ] **Step 1:** Add to `selfCheck()`: push 400 samples via the same code path → `history.length===300`; `drawGraph()` with `history=[0]` produces a path string without `NaN`.
- [ ] **Step 2:** Reload `?demo`, confirm those assertions fail.
- [ ] **Step 3:** Implement: SVG `viewBox="0 0 300 40" preserveAspectRatio="none"`, width 100%, height 40px; line path stroke `#2f8f8a` width 1.2 (`vector-effect: non-scaling-stroke`), fill path same shape closed to bottom with opacity .08. Y scale = `Math.max(1, ...history)`. Sample pushed in `render()` (and pushed `0` in idle).
- [ ] **Step 4:** Reload `?demo`: assertions pass; after ~20 s screenshot shows a moving line.

### Task 3: Ambient idle clock

**Files:**
- Modify: `public/index.html` (markup `<div id="clock">`, CSS, `render()` idle branch, 1 s clock tick)

- [ ] **Step 1:** Implement: when no unfinished torrents, hide `#speed`, `#sub`, `#graph`, `#list`; show `#clock` (time `HH:MM` 88px weight 200 `#5a5a5a`, date line 14px `#3a3a3a`, plus small "All downloads done"). Use `toLocaleTimeString([], {hour:'2-digit', minute:'2-digit'})`. Drop the `.idle` opacity rule (clock is already dim).
- [ ] **Step 2:** `?demo=idle` screenshot shows clock; `?demo` shows list (no clock); `?demo=403`/`down` still show their messages.
- [ ] **Step 3:** Copy final file check: open `http://127.0.0.1:8080` in the real monitor (Manuel) — press F5.

(Not a git repo, so no commit steps.)
