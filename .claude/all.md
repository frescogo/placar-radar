# Plan: Convert FrescoGO! from Processing to pico-atmos

## References

- Pingus Patterns: https://fsantanna.github.io/pingus/
- pico-sdl API: https://github.com/fsantanna/pico-sdl/blob/main/lua/doc/api.md
- pico-rocks (example): https://github.com/atmos-lang/pico-rocks/
- Atmos manual: https://github.com/atmos-lang/atmos/blob/main/doc/manual-out.md

## Assumptions

- Serial/radar communication is solved (external Lua library).
- A Lua JSON library is available for `conf.json`.
- Estimated total: ~1090 lines (down from ~1710 in Processing).

## Architecture: 5 Pingus Patterns Applied

| Pattern               | Processing (current)              | pico-atmos (target)                     |
|-----------------------|-----------------------------------|-----------------------------------------|
| Finite State Machines | `ESTADO` string + nested ifs      | `watching`/`par_or` (states = scopes)   |
| Continuation Passing  | implicit in `draw()` loop         | sequential code with `await`            |
| Dispatching Hierarchy | `draw()` → `draw_jogo()` → ...    | `every :draw` in each spawned task      |
| Lifespan Hierarchy    | manual (none, really)             | `pin` + lexical scoping aborts children |
| Signaling Mechanisms  | global vars                       | `emit`/`await` between tasks            |

## UI Layout (always visible)

The screen is an 11x8 grid (W=width/11, H=height/8):

```
+-------------+-------------+-------------+
|  logo LEFT  |   MM:SS     |  logo RIGHT |
|  name LEFT  |  (v5.3.0..) |  name RIGHT |
|   (rows 0-3)|  descanso   |   (rows 0-3)|
+-------------+-----+-------+-------------+
|              | red | drops |             |
|  (middle band, white, rows 3-5)         |
+-------------+-----+-------+-------------+
|  hits LEFT  | referee/pre |  hits RIGHT |
|  pts  LEFT  |   record    |  pts  RIGHT |
|   (rows 5-8)|   TOTAL     |   (rows 5-8)|
+-------------+-------------+-------------+
```

All zones are always rendered. Logic fills in data progressively.

## Steps (top-down, small increments)

Each step produces a runnable program.
UI-first: the static frame appears from step 01.

### Step 01 — Window + UI frame (static) [DONE]

- `main.atm`: init pico, fullscreen.
- Draw the full static layout:
    - White background.
    - Top-center: black rect with "05:00" text (hardcoded).
    - Middle band: white rect with red circle + "0" drops.
    - Bottom-center: black rect with "0" total.
    - Left/right: "Atleta 1" / "Atleta 2" names.
- No interaction yet — just the visual frame.
- **~40 lines**

### Step 02 — Outer loop + state transitions

- Outer loop: "ocioso" state.
- CTRL-UP → "sacando" (show start sound placeholder text).
- First LEFT/RIGHT → "jogando".
- CTRL-DOWN → "queda" → back to "ocioso".
- Use `watching`/`par_or` for state machine.
- Visual: show state name somewhere for debug.
- **~80 lines cumulative**

### Step 03 — Timer countdown (live)

- `conf.atm`: load `tempo` from config (or hardcode 300s).
- `par_or`: timer task vs gameplay.
- Timer task: update MM:SS display every second.
- Match ends when timer reaches 0.
- **~110 lines cumulative**

### Step 04 — Drops + timer penalty

- CTRL-DOWN increments drop counter.
- Drop count displayed in red circle.
- Each drop subtracts time (quedas penalty).
- Truce logic (tregua: 1 free drop per minute).
- **~140 lines cumulative**

### Step 05 — Hits (keyboard mode)

- LEFT/RIGHT arrows register hits per player.
- Store hits in sequences (list of lists).
- Speed calculated from inter-hit timing (manual mode).
- Flash last speed on the player's side (middle band).
- Direction arrow shown briefly.
- **~200 lines cumulative**

### Step 06 — Scoring + display

- Port `_jogo_lado` scoring: top-N hits, quadratic formula.
- Display per-player: hit count (+ limit), points.
- Display total in bottom-center.
- **~330 lines cumulative**

### Step 07 — Sound

- Hit sounds mapped to speed ranges (50-100+).
- Drop, start, restart, 30s warning, end sounds.
- Clap for backhands (Z/M keys).
- **~360 lines cumulative**

### Step 08 — Icons + logos + details

- Load and draw logos (left/right images).
- Speed icon, racket icon, whistle icon, trophy icon.
- Rest time display (descanso countdown).
- Record display.
- Config params text at top.
- **~450 lines cumulative**

### Step 09 — Name editing

- CTRL-1/CTRL-2/CTRL-0/CTRL-9: enter "digitando" state.
- Typed characters update name, ENTER confirms.
- Red blinking cursor while editing.
- **~500 lines cumulative**

### Step 10 — End-of-match screen

- "terminado" state: red timer, 00:00.
- Show medias (max, min, top-half/bottom-half averages).
- Center column border.
- **~550 lines cumulative**

### Step 11 — Radar integration

- Serial reading task (lib assumed).
- `radar_be` protocol: parse bE packets, validate, filter.
- Direction buffer, timing guards (RADAR_IGUAL/OPOSI).
- Replace keyboard hits with radar-detected hits.
- Radar status icon (ok/error).
- **~700 lines cumulative**

### Step 12 — Autonomous mode

- CTRL-A toggles auto mode (green indicator).
- Auto drop detection (3.5s no-hit timeout).
- Auto restart after drop (no referee needed).
- Ignore last hit before drop.
- **~740 lines cumulative**

### Step 13 — Advanced rules

- Equilibrium (cap dominant player).
- Continuity bonus (consecutive hit streaks).
- Power hits (top forehand/backhand attacks).
- Trinca (3-player) mode.
- **~900 lines cumulative**

### Step 14 — Reports

- End-of-match: screenshot (PNG), report (TXT), results (CSV).
- Format matching current Processing output.
- **~970 lines cumulative**

### Step 15 — Warmup + remaining controls

- CTRL-E warmup mode (timed, no drops).
- CTRL-R restart, CTRL-Q quit, CTRL-S save.
- CTRL-BACKSPACE undo last sequence.
- CTRL-I invert sides, CTRL-+/- manual drop adjust.
- Blinking timer at 5s.
- **~1090 lines cumulative**

## File Structure (target)

```
placar/
    main.atm        ;; init, outer loop, background
    match.atm       ;; match lifecycle (sacando/jogando/queda/termino)
    score.atm       ;; scoring logic (_jogo_lado, jogo_calc)
    radar.atm       ;; serial communication + radar protocol
    draw.atm        ;; UI rendering tasks (layout, names, medias)
    sound.atm       ;; sound playback helpers
    conf.atm        ;; configuration loading (conf.json)
    report.atm      ;; end-of-match report generation
    data/            ;; assets (unchanged)
```
