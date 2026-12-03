# ELYSIUM MARS MUSIFICATION · Technical Overview

> An endless band played by two seismometers: three InSight marsquakes recorded in Elysium Planitia (2019) and the live Elysium blockchain (Kinetiq · Hyperliquid L2 · Chain ID 99901). One self-contained HTML file. Web Audio API + Canvas 2D. No libraries, no build step.

**Live:** https://seis.monster/mars/ · **Author:** SHOOK ([@ALLSH00K](https://x.com/ALLSH00K)) · SE1STR0N1CA / seis.monster lineage · **License:** MIT

---

## Contents

1. [At a glance](#1-at-a-glance)
2. [File anatomy](#2-file-anatomy)
3. [Architecture](#3-architecture)
4. [Data source 1 — InSight marsquakes](#4-data-source-1--insight-marsquakes)
5. [Data source 2 — the Elysium chain](#5-data-source-2--the-elysium-chain)
6. [Performers and the shared feature model](#6-performers-and-the-shared-feature-model)
7. [Sound engine](#7-sound-engine)
8. [Composition: clocks, harmony, sets](#8-composition-clocks-harmony-sets)
9. [The band](#9-the-band)
10. [Fusion engines A · B · C · D](#10-fusion-engines-a--b--c--d)
11. [Visuals](#11-visuals)
12. [User interface](#12-user-interface)
13. [Internationalisation](#13-internationalisation)
14. [Compatibility and audio start](#14-compatibility-and-audio-start)
15. [Network, privacy and failure modes](#15-network-privacy-and-failure-modes)
16. [Performance](#16-performance)
17. [Public JavaScript API](#17-public-javascript-api)
18. [Configuration reference](#18-configuration-reference)
19. [Version history](#19-version-history)
20. [Credits and data](#20-credits-and-data)

---

## 1. At a glance

| | |
|---|---|
| **Format** | Single HTML file (~1.29 MB), runs from any static host |
| **Audio** | Web Audio API: granular wavetable synthesis from real data, convolution reverb, delays, Riley-style time-lag accumulator |
| **Visuals** | Canvas 2D: MOLA terrain of Elysium Mons + chain "bedrock" helicorder; Pixel / ASCII / Hybrid modes |
| **Data 1** | Nine bundled MiniSEED files: InSight SEIS VBB, three marsquakes × BHU/BHV/BHW |
| **Data 2** | Live block headers from the public Elysium JSON-RPC (`rpc.elysium.kinetiq.xyz`) |
| **Music** | G major · Gadd9 · 108 BPM · permanent G pedal · HOME every 140 bars · new set every 95 bars |
| **Rule** | The data never chooses free pitch or timing. It chooses *touch*: how loud, how busy, which safe note, how bright |
| **Languages** | English · 中文 · Русский · Français |
| **Start** | Mars plays on the first press (bundled data); the chain joins at the next bar line once its tape is ready |

---

## 2. File anatomy

The HTML holds nine blocks, in load order:

| # | Block | Purpose |
|---|---|---|
| 1 | `<head>` | Viewport, favicons (MOLA Elysium Mons / Hecates / Albor PNGs + apple-touch-icon), header comment with full design notes |
| 2 | `<style>` | Phosphor CRT theme (mint `#bff1e5`, rust `#e0663a`, blue `#7fb2c9`), layout, drawer, modal, mobile rules |
| 3 | `<body>` markup | `#vision` canvas, header (title, scene label, chain label, Chain ID link, `$SEIS` CA), nav, caption, ensō button, HUD, drawer, README modal |
| 4 | i18n script | `CONTRACT_ADDRESS`, `TOKEN_URL`, EN/ZH/RU/FR dictionaries, `applyLang()`, copy-to-clipboard, nav wiring |
| 5 | `ELYSIUM_BUNDLE` | The nine MiniSEED files as base64 (~580 KB) |
| 6 | `chain-feed` | The Elysium RPC poller and rolling block tape (PERCEIVE, live) |
| 7 | `mseed-parser` + engine | Steim1/2 MiniSEED decoder, Mars + chain REASON, audio graph, band, sets, fusion engines, transport, drawer visualisation |
| 8 | `ELYSIUM_TERRAIN` | MOLA elevation grids (~360 KB): 0.125° regional + 1° global |
| 9 | `chain-view` + `elysium-vision` | The chain inside the picture (bedrock, weather, drum) and the terrain renderer, glyph layer, HUD |

Everything is plain ES2020 in classic `<script>` blocks that share one global lexical scope.

---

## 3. Architecture

The engine follows the SeisConduct loop used across the SE1STR0N1CA instruments:
**PERCEIVE → REASON → PLAN → ACT → REFLECT**.

```mermaid
flowchart LR
  subgraph PERCEIVE
    A[ELYSIUM_BUNDLE<br/>9 × MiniSEED] --> B[Steim2 decode<br/>UVW → Z rotation]
    C[Elysium RPC<br/>JSON-RPC batches] --> D[Rolling tape<br/>6,000 blocks · 10 min]
  end
  subgraph REASON
    B --> E[Mars features<br/>HP 0.08 Hz · LP 1.2 Hz]
    D --> F[Chain features<br/>log · 20 s detrend · 0.5 s smooth]
  end
  E --> G[(Six performers)]
  F --> G
  subgraph PLAN
    G --> H[Phases per seat<br/>FLOOR ONSET PEAK CODA DRIFT]
    H --> I[Engine A/B/C/D<br/>role seating · conduct]
  end
  subgraph ACT
    I --> J[Room · Singer · Rhythm<br/>granular voices]
    J --> K[Bus: reverb · delay · accumulator · LP]
    K --> L((Speakers))
  end
  J --> M[VBUS event bus] --> N[Vision: terrain + bedrock]
  I --> O[REFLECT · band log]
```

**Scheduling:** a 25 ms `setInterval` (`TICK_MS`) schedules 16th-note steps up to 150 ms ahead (`LOOKAHEAD`) on the `AudioContext` clock. `plan()` runs every 0.25 s; chain performers are rebuilt every 2 s (`REBUILD_S`).

---

## 4. Data source 1 — InSight marsquakes

### The events

| Event | Sol | Local time | Station | Rate | Length | Home seat |
|---|---|---|---|---|---|---|
| `mqs2019drgb` | 85 | 13:12 LMST (midday) | XB.ELYSE.03 | 10 sps | 60.0 min | Room |
| `mqs2019fddj` | 105 | 18:29 LMST (dusk) | XB.ELYSE.03 | 10 sps | 14.8 min | Singer |
| `mqs2019fxyu` | 116 | 19:50 LMST (dusk) | XB.ELYSE.02 | 20 sps | 53.2 min | Rhythm |

Each event is three VBB components (BHU, BHV, BHW), nine files in total, bundled as base64 in `window.ELYSIUM_BUNDLE` and decoded at load.

### PERCEIVE (Mars)

- **MiniSEED decoding** (`mseed-parser`): Steim1 / Steim2 compressed frames, record headers, start times, sample rates. Traces are grouped by event id (`mqsYYYY…`) and sliced to their common time window.
- **VBB rotation:** U/V/W are rotated to a vertical Z using the SEIS VBB orientations (`VBB_ORIENT`: azimuth/dip per axis) and a 3×3 inverse (`uvwToZ`).
- **Mars time:** UTC start → Mars Sol Date → local mean solar time at InSight's longitude (135.623°E), counted in sols from landing (26 Nov 2018). This drives the event labels and the sol clock's starting hour.

### REASON (Mars)

| Step | Detail |
|---|---|
| Demean + taper | 30 s cosine taper at both ends |
| High-pass | 0.08 Hz zero-phase biquad (VBB long-period drift) |
| Event band | 1.2 Hz zero-phase low-pass copy (`FEATURE_LP_HZ`) for analysis and warm wavetables |
| Scaling | Robust: 99.5th percentile + `tanh` soft-clip (glitch-proof) |
| Frames | Hop 0.5 s, window 4 s |
| Features | Own-scale envelope `M`, smoothed `Ms` (±16 frames ≈ ±8 s), `slope` (16-frame difference), zero-crossing density `zcrZn`, derivative energy `derU`; shared-scale `Mx` (band energy across all events) and `Ax` (>1.2 Hz wind/lander energy) |
| Zero crossings | Hysteresis ±0.04 with sub-sample position, slope sign and slope rank → drive hats |

---

## 5. Data source 2 — the Elysium chain

### Why a blockchain fits a seismic engine

Elysium (Arbitrum Orbit, operated with Conduit, gas in HYPE, settles to HyperEVM) produces **one canonical block every 100 ms**. That makes the network a **10-samples-per-second instrument**, the same rate as the 10 sps VBB channels the engine was built for. Each block is one sample on three channels:

| Channel | Value per block | Musical home seat |
|---|---|---|
| **GAS** | `log1p(gasUsed)` | Room |
| **TXN** | `log1p(transactions.length)` | Singer |
| **WGT** | `log1p(gasUsed / max(1, txCount))` | Rhythm |

### PERCEIVE (chain) — `chain-feed`

| Mechanism | Detail |
|---|---|
| Endpoint | `https://rpc.elysium.kinetiq.xyz`, standard JSON-RPC, read-only |
| Backfill | `eth_blockNumber`, then the last **1,800 blocks** (3 min) in batches of 50 `eth_getBlockByNumber(…, false)`; a failed batch halves its size |
| Ready | ≥ 600 blocks (60 s) and the head clock running (`CHAIN.ready`) |
| Live poll | Every 400 ms: one batch `[eth_blockNumber, getBlock(next … next+K)]`, K = 6–40 by poll interval; exponential back-off to 6 s on errors; ≥ 2 s when the tab is hidden |
| Tape | Parallel arrays (`gas`, `txn`, `ts`) trimmed to **6,000 blocks** (10 min) |
| Gaps | If the tab sleeps or the RPC stalls (> 300 blocks behind), missing blocks are held at the last value so the tape never tears |
| Block rate | Measured from block timestamps (1 s granularity) over the last minute, smoothed |
| Head clock | A smoothed estimate of the newest stored block in `performance.now()` time; slews 15 % toward each observation, hard-resets beyond 60 blocks of error |
| Finality | Every 8 s: `eth_getBlockByNumber('finalized')` (fallback `'safe'`). A jump of > 300 blocks = a batch settled on HyperEVM → `onBatch()` |

### REASON (chain) — `reasonChain()`

Recomputed from the whole tape every 2 s:

1. `log1p` per block per channel.
2. **Detrend:** subtract a 20 s centred moving average. Partial windows at the edges, so there's **no taper** and the live edge stays live.
3. **Event band:** two 0.5 s moving averages (≈ 1 Hz low-pass).
4. Robust scaling as Mars (99.5th percentile + `tanh`).
5. Frames and features identical in shape to Mars (hop 0.5 s, window 4 s, `M`, `Ms`, `slope`, `zcrZn`, `derU`, zero crossings with ranks), plus:
   - `Mx`: the channel's real level (4 s average of log values), placed between its 2nd and 98th percentiles on the tape → *how busy the chain really is*;
   - `Ax`: block-to-block jitter above the event band → the chain's "wind".

### The batch cycle

`cycleState()` = time since the newest finalized block ÷ the ~15 min batch cadence → `f ∈ [0, 1.25]`, giving `dayness`, `night`, an `hh:mm` readout and a part: `settled` (< 12 %), `open` (< 50 %), `pending` (< 85 %), `deep`. If the RPC exposes no finality tag, a 15-minute wall clock stands in.

---

## 6. Performers and the shared feature model

All six performers share one shape, so every voice function works on either world:

```js
{
  id, kind: 'mars' | 'chain', rate, n, hop, nF,
  data:  { U, V, W },          // full-band, robust-scaled (−1…1)
  dataF: { U, Z },             // event band + combined
  feat:  { M, Ms, slope, Mx, Ax, zcrZn, envU, derU },   // per-frame features
  zc:    { pos, slope, rank }, // zero crossings
  buf:   { U, V, W, UF, ZF },  // AudioBuffers at 880× (see §7)
  base, secPerSample
}
```

For chain performers, V/W are the other two channels (GAS → TXN, WGT; TXN → WGT, GAS; WGT → GAS, TXN), which supply texture.

**Playheads** (`idxAt(e, t)`):

| Kind | Rule |
|---|---|
| Mars | `idx0 + (t − t0) × SCAN × rate`, looping the event (SCAN default 16×) |
| Chain | `blockAt(t) − first`, with `blockAt(t) = headClock(perf(t)) − LAG × blockRate`: the band hears each block **LAG** seconds after it was made (default 4 s) |

---

## 7. Sound engine

### Wavetable grains at the 880× standard

Every audio source is the data itself. Each channel is resampled (4-point cubic, synchronous JavaScript) into an `AudioBuffer` at **880× its sample rate**, so 1 Hz of ground motion (or of chain activity) becomes **880 Hz (A5)**. A grain is an `AudioBufferSourceNode` reading a slice of that buffer:

- **Pitch:** the slice is looped at `loopLen = rate / f0`, so the waveform of the quake (or of block history) *is* the oscillator timbre at the chosen note.
- **Envelopes:** Hann (`setValueCurveAtTime`), `perc` (fast attack, exponential decay) and `organ` (held, quick release).
- **Sources:** event band `UF`/`ZF` for warm pads and melody; full band `U/V/W` for hats, air and runs.

### Audio graph

```mermaid
flowchart LR
  subgraph Voices
    R[Room] --> RL[LP 2.4 kHz<br/>+ chord-block sweep]
    A[Air] --> AH[HP 3.8 kHz]
    S[Singer] --> SL[LP 3.2 kHz]
    RU[Runs] --> RH[HP 500 Hz]
    B[Bass] --> BL[LP 420 Hz]
    K[Kick] --> KL[LP 170 Hz]
    RM[Rim] --> RB[BP 1.9 kHz]
    H[Hats] --> HH[HP 2.6 kHz]
  end
  RL & AH & SL & RH & BL & KL & RB & HH --> SUM[Sum] --> DC[DC block 24 Hz] --> LP[Master LP]
  SUM --> REV[Convolver<br/>6 s synthetic tail] --> LP
  SUM --> DLY[Delay · dotted 8th<br/>fb 0.36 · LP 2.6 kHz] --> LP
  SUM --> TLA[Time-lag accumulator] --> LP
  LP --> CMP[Compressor<br/>−18 dB · 3.5:1] --> MU[Make-up ×2.2] --> MG[Master gain] --> AN[Analyser] --> OUT((Output))
```

**Time-lag accumulator** (after Terry Riley's two linked tape recorders): two long delays of **3 bars** and **5 bars**, each feeding itself and the other through a `fb·[[.6,.4],[.4,.6]]` matrix (maximum loop gain = `fb` ≤ 0.85). Each pass loses high end (LP 3.8 / 3.1 kHz) and goes through a `tanh` soft saturator with slope ≤ 1, so the loop is always stable. Slow wow LFOs (0.31 Hz and 0.23 Hz) modulate the delay times, and the two machines are panned ±0.55. Feedback is set every plan (see §9).

**Mariner** adds a string-ensemble chorus send and a resonant room-filter sweep, one rise and fall per chord block.

---

## 8. Composition: clocks, harmony, sets

### Fixed frame

| Element | Value | Origin |
|---|---|---|
| Key / chord | G major, Gadd9 home | — |
| Tempo | 108 BPM (16th = 139 ms) | — |
| Pedal | G1 + G2, permanent | — |
| Chord blocks | 5 bars | Sol 85 = 5 × 17 |
| Melody cell | 7 eighths | Sol 105 = 3 · 5 · 7 |
| Bass ostinato | 4 beats | Sol 116 = 4 × 29 |
| HOME | every 140 bars (all loops realign on G) | lcm(20-bar chord loop, 7 eighths, 1 bar) |
| Sets | every 95 bars (≈ 3.5 min) | 19 chord blocks |
| Melody scale | G major pentatonic D4…A5; runs G5…E7 | safe over every chord |

### Three clocks

1. **Loops**: 5 / 7 / 4 drift and realign every 140 bars at HOME.
2. **Sol clock**: each HOME cycle is one hour of a Martian day, starting at the room event's local hour. It sets brightness, wind, dusk echoes and night, and picks each cycle's **harmonic variant** from a day-part pool. **Sol swing:** every 4th bar is stretched by the sol/day ratio (1.0275).
3. **Batch cycle** (chain): unsettled time adds accumulator feedback (scaled by how much of the band the chain holds); a settled batch triggers a home swell.

### Harmonic variants

One variant per HOME cycle (loops 2–6 of 7; loops 1 and 7 are always Home):

| Variant | Progression |
|---|---|
| Home | Gadd9 · Em7 · Cmaj7 · Dsus4 |
| Am turn | Gadd9 · Am7 · Cmaj7 · Dsus4 |
| Naive | Dsus4 · Em7 · Cmaj7 · Em7 |
| Resolve | Gadd9 · Em7 · Cmaj7 · Dsus4→D |
| Bm lift | Gadd9 · Bm7 · Cmaj7 · Dsus4 |
| Wander | Cmaj7 · Em7 · Am7 · Dsus4 |
| Lydian sky | Gadd9 · A/G · Gadd9 · A/G |
| Minor night | Em9 · Cmaj7 · Am7 · Dsus4 |

Day pools: night → Minor night, Naive, Wander · dawn → Am turn, Resolve, Wander · day → Lydian sky, Bm lift, Am turn · dusk → Resolve, Naive, Am turn.

### Sets (arrangements)

Every 95 bars the band changes **how** it plays, and the performers swap seats (six permutations, shifting each lap; 36 sets ≈ 2 h 7 min before a pairing repeats). Set 1 opens on **Mariner**.

| Set | Character |
|---|---|
| Band | Full kit, normal balance |
| Curved Air | Runs ×2.2, lighter drums, kick on one |
| Dub | Bass up, long space, accumulator leans in |
| Mariner | No drums, held bass, Gadd9 ↔ E♭maj7 blocks, string-ensemble chorus, filter sweep per chord block |
| Broken | Broken kick and bass patterns, hats ×1.5 |
| Drone | Room up, bass low, no drums |

Numbers are multipliers on existing voices and glide over ≈ 4 s; key, tempo and speed never change. **PLAY NOW** (drawer, `M`, `Shift+1–6`) switches set at the next bar.

---

## 9. The band

Three seats, each read by whichever performer holds it:

| Seat | Voices | Data → touch |
|---|---|---|
| **Room** | G pedal, Gadd9-family pad, wind shaker | `Mx` → level and brightness; `Ax` → wind density; phase → space |
| **Singer** | Naive melody (additive 7-note cell, home note first), Riley runs (5-note cell, bursts) | `Ms`/phase → density and when to play the cell; `zcrZn` → which safe note; `derU` → brightness; runs fire on ONSET/PEAK |
| **Rhythm** | Bass ostinato, kick, rim, hats | Zero crossings of the full band → **hats** (slope rank sets accent and open/closed); phase → density; kick/bass patterns by set |

### Phases (per seat, every 0.25 s)

```
slope >  0.06           → ONSET
Ms    >  0.55           → PEAK
slope < −0.02, Ms ≥ .18 → CODA
Ms    <  0.18           → FLOOR
otherwise               → DRIFT
```

A candidate must hold for 6 plans (1.5 s) before it's adopted. Each phase sets multipliers (`lvl`, `dens`, `runs`, `space`) that glide 8 % per plan.

### Accumulator

Feedback = `0.4 + 0.33·coda + 0.12·night + set.fb + 0.1·batchNight·chainWeight − 0.35·settle`, capped at 0.85. Members in CODA/FLOOR and the night raise it, so swells pile up and dissolve. A settled batch drops it sharply (`settle` decays ×0.965 per plan).

---

## 10. Fusion engines A · B · C · D

Chosen live in **Controls → FUNCTIONS**, saved per browser (`localStorage: elysium-mars-fn`). **MARS ⇄ CHAIN** (`P.mix`, 0–1) means something different in each:

| Engine | What happens | MIX controls |
|---|---|---|
| **A Conductor** | All seats Mars. Chain level `L` (mean `Mx` of GAS + TXN) scales phase density ×(1 + mix·(L − 0.5)·0.9) and master brightness ×(1 + mix·(L − 0.5)·0.6) | Depth |
| **B Duet** *(default)* | Six performers. At each set, `roleSources(k)` seats `n = round(3·mix ± jitter)` chain performers (≥ 1 if mix > 0.15, ≤ 2 if mix < 0.85) via a deterministic per-set hash; the rest are Mars | Share of seats |
| **C Cross** | All seats Mars (sound + features), plus A's conducting. Every 4 s, with probability = mix, each quake's playhead jumps to the frame whose `Ms` quantile matches the chain level, so busy blocks send the band into the quake's peak and quiet blocks into its coda | Jump probability |
| **D Layers** | Room and Rhythm stay Mars; the Singer seat goes to TXN; hats come from WGT zero crossings under the Mars bass and kick | On above 5 % |

In every engine, when the chain holds seats or conducts: a settled batch plays a **home swell** (Gadd9 pad + G, D on the room; a high G organ note on the singer) and releases the accumulator.

**Seating changes are bar-synchronous:** a change of engine or mix, or the chain becoming ready (`'join'`), sets `S.rolesDirty`; `setRoles()` re-seats at the next downbeat and logs `ELYSIUM JOINS` / `BAND RE-SEATED`.

---

## 11. Visuals

### Terrain (from V24)

- **Data:** `ELYSIUM_TERRAIN`: MarsTopo719 MOLA spherical-harmonic model (Wieczorek, SHTOOLS) on a 0.125° grid over 0–36°N, 125–170°E (288 × 360) plus a 1° global grid. Heights are above the reference ellipsoid; Elysium Mons peaks at +14.0 km.
- **Scenes:** Rise, Plains, Caldera, Orbit (globe), with **Auto** cycling. Hillshading follows the sol clock (long shadows and blue light at dusk, starlight at night). Every scene opens in dust (after Mariner 9's 1971–72 arrival).
- **Event mapping:** singer notes light contour rings at their own height on the volcano; the kick makes the terrain shudder; hats spark along Cerberus Fossae; Curved Air runs become dust devils; accumulator feedback lengthens glyph trails; HOME closes an ensō around the caldera.
- **Modes:** Hybrid *(default)*, ASCII (paint-by-numbers digits 0–9, after the hand-coloured Mariner 4 image of 1965), Pixel (ordered Bayer dither).

### The chain in the picture (`chain-view`)

| View | Rendering |
|---|---|
| **Split** *(default)* | Mars above; the chain below as **bedrock strata**: one cell per block (10 per second), rows wrap like a seismograph drum, newest layer on top. Brightness = gas; ASCII digits = transactions; **mint** = not yet final, **blue** = final, **rust** = newest 12 blocks; a helicorder trace of GAS runs through each layer. The band grows from 24 % to 48 % of the screen as the chain takes seats |
| **Weather** | Full terrain; every new block falls as a digit (speed by gas); chain voices fall as larger drops with splash rings; a settled batch raises a dust storm |
| **Mars** | Terrain only |
| **Chain** | Strata full screen, below the header |
| **Drum** | One seismograph with six traces (three quakes, three channels); the three seated are lit in their seat colour; events spark at the trace's right edge |

The rust **listening caret** marks the block the band is hearing (`blockAt(now)`). Chain voices rise from it as glyphs. A settled batch sweeps a blue band down the bedrock.

**Event bus:** voices push `{type, t, src, …}` onto `VBUS`; each frame the vision drains events whose audio time has arrived. `src` (`'mars'`/`'chain'`) routes each event to the terrain or the chain view.

**Rendering cost:** the terrain is redrawn at ≤ 30 fps, the bedrock field at ≤ 10 fps (cached offscreen), and the glyph layer every frame. Device pixel ratio is capped at 2.

---

## 12. User interface

| Area | Contents |
|---|---|
| **Header** | Title · scene label · `ELYSIUM BLOCK #… · blocks/s` · **Elysium Chain ID 99901** (links to `elysium.kinetiq.xyz/stats`) · `$SEIS · CA` with copy |
| **Nav** | PLAY/STOP · scene (Auto/Rise/Plains/Caldera/Orbit) · view (Split/Weather/Mars/Chain/Drum) · mode (Hybrid/ASCII/Pixel) · Controls · Readme · GitHub · X · `$SEIS` (Montra token page) · language |
| **Ensō (火)** | Main play/stop button |
| **HUD** | Sol clock and part · batch cycle and engine (once the chain is seated) · chord · variant · bar · HOME countdown · set and next-set countdown · seat → performer → phase · accumulator feedback |
| **Drawer** | FUNCTIONS (engine, view, MIX) · Mars event list · Elysium chain feed (RPC, tape, batch, seats) · Begin/Clear · sol swing · sets with PLAY NOW · live readouts · lane visualisation with loop clocks and spectrum · sliders (Room, Singer, Rhythm, Curved Air, Filter, Speed, Scan, Lag, Space, Accumulator, Volume) · band log |
| **README** | One combined Original + Onchain text, with Wikipedia links for InSight and Elysium Mons; `$SEIS` contract block |
| **Keys** | `Space` play/stop · `M` Mariner now · `Shift+1–6` play set now · `H`/`A`/`P` mode |

Loading is silent: no "buffering" notice is shown. Mars is already playing, and the chain appears when it joins.

---

## 13. Internationalisation

- `data-i18n` attributes plus per-language HTML dictionaries (`ZH_HTML`, `RU_HTML`, `FR_HTML`) for markup; `tr()` / `trU()` for dynamic strings (HUD, captions, chips, log-facing labels).
- `applyLang()` swaps markup while preserving live values inside it, then refreshes engine-owned text (FUNCTIONS, chain chips, speed map, set buttons).
- The choice is saved in `localStorage` (`elysium-mars-lang`), with try/catch for private modes.
- v26-2 note: the **combined README is English**. 中文 / RU / FR still show the previous two-part README until translated.

---

## 14. Compatibility and audio start

**Targets:** iOS/iPadOS Safari 14.1+, Android Chrome 84+, desktop Chrome / Edge / Firefox / Safari on Windows, macOS and Linux. The baseline is set by the `??` operator and flexbox `gap`; the chain code adds only `fetch` + `AbortController` (older baseline).

### iPhone / WebKit start (from V22, unchanged)

1. Inside the tap, **synchronously**: set `navigator.audioSession.type = 'playback'` where supported (iOS 17+, plays with the silent switch on) → create `AudioContext` (`webkitAudioContext` fallback, `latencyHint: 'playback'`) → `ctx.resume()` → play a 1-frame silent buffer (unlock).
2. Play buffers are built by **synchronous cubic resampling in JS** (no `OfflineAudioContext`, no `await` before `resume()`), which keeps WebKit's user-activation rule satisfied.
3. Resume is awaited with a 4 s timeout; Begin can never stay locked.
4. Interruptions (lock screen, app switch, call) set the context to `suspended`/`interrupted` → the HUD shows **TAP TO RESUME AUDIO**; resume runs on `pointerup`/`touchend`, `visibilitychange` and `pageshow` (back/forward cache).

### Other safeguards

DPR capped at 2 · `localStorage` wrapped in try/catch · clipboard fallback (`navigator.clipboard` → `execCommand('copy')` → prompt) · `ResizeObserver` guarded · `orientationchange` handled · no `?.`, `catch {}`, `.flat()`, private fields or other post-2020 syntax.

---

## 15. Network, privacy and failure modes

| Item | Behaviour |
|---|---|
| Requests | About 2–3 JSON-RPC requests per second while open (live poll + finality every 8 s); slower in a hidden tab |
| Privacy | Reads public block headers only. No wallet, no keys, no signing, no cookies, no analytics |
| Offline Mars | The marsquakes and the terrain are bundled; the instrument plays fully without network |
| RPC down / blocked | HUD and header show *chain unreachable · retrying*; boot retries with back-off (≤ 15 s); **Mars keeps playing** |
| CORS | The page depends on the public RPC allowing browser requests from its origin. Opened as `file://` (origin `null`), the RPC may refuse; Mars still plays |
| Gaps | Held at the last value and logged (`feed gap · N blocks held`) |
| No finality tag | 15-minute wall-clock batch cycle stands in |

---

## 16. Performance

| Task | Cost (desktop, measured) | Notes |
|---|---|---|
| Mars REASON + buffers | Once at load / first press | Synchronous by design (V22) |
| Chain rebuild | ≈ 24 ms every 2 s with a full 10-min tape | Re-analysis plus 7 fresh AudioBuffers (~1 MB). Expect ~100 ms on older phones; the 150 ms scheduling look-ahead covers it |
| Scheduler | 25 ms tick, 150 ms look-ahead | Backlog is skipped after stalls |
| Bedrock field | ≤ 10 fps, offscreen cache, glyph atlas | Redrawn only on new blocks, finality, mode or layout change |

If a slow phone crackles once the chain joins, the rebuild is the first place to look: raise `REBUILD_S` or shorten `WINDOW_BLOCKS`.

---

## 17. Public JavaScript API

`window.ElysiumMars` exposes the running instrument for scripting and debugging:

```js
ElysiumMars.begin();              // start (call from a user gesture)
ElysiumMars.stop();
ElysiumMars.setEngine('C');       // 'A' | 'B' | 'C' | 'D'
ElysiumMars.setView('drum');      // 'split' | 'weather' | 'mars' | 'chain' | 'drum'
ElysiumMars.params.mix = 0.8;     // live parameters (sliders write here)
ElysiumMars.events;               // Map of Mars performers
ElysiumMars.chainPerformers;      // Map: GAS / TXN / WGT
ElysiumMars.roles;                // { room, singer, rhythm } → current performers
ElysiumMars.chain;                // feed state: head, first, last, rate, finalized, batches, status
ElysiumMars.state;                // engine state: step, set, phases, accumulator …
ElysiumMars.functions;            // { engine, view }
ElysiumMars.loadArrayBuffers([…]);// load other MiniSEED data programmatically
```

---

## 18. Configuration reference

| Constant | Value | Where | Meaning |
|---|---|---|---|
| `BPM` | 108 | engine | Tempo |
| `CHORD_BARS` / `CELL_LEN` / `BASS_BEATS` | 5 / 7 / 4 | engine | Loop lengths from the sol numbers |
| `HOME_BARS` / `SET_BARS` | 140 / 95 | engine | HOME and set cadence |
| `BASE_SPEED_TARGET` | 880 | engine | Speed standard (1 Hz → A5) |
| `HP_CUTOFF_HZ` / `FEATURE_LP_HZ` | 0.08 / 1.2 | engine | Mars conditioning |
| `LOOKAHEAD` / `TICK_MS` | 0.15 s / 25 ms | engine | Scheduler |
| `RPC_URL` | `https://rpc.elysium.kinetiq.xyz` | chain-feed | Data endpoint |
| `CHAIN_ID` / `BLOCK_HZ` | 99901 / 10 | chain-feed | Network, nominal rate |
| `WINDOW_BLOCKS` / `BACKFILL_BLOCKS` / `MIN_BLOCKS` | 6000 / 1800 / 600 | chain-feed | Tape 10 min · history 3 min · ready at 60 s |
| `POLL_MS` / `POLL_MAX_MS` / `FINAL_MS` | 400 / 6000 / 8000 | chain-feed | Poll, back-off ceiling, finality poll |
| `BATCH_MIN` | 15 | chain-feed | Batch cadence used by the cycle |
| `DETREND_S` / `SMOOTH_S` / `REBUILD_S` | 20 / 0.5 / 2 | engine | Chain conditioning and refresh |
| `P.lag` | 4 s (3–60) | slider | How far behind the head the band listens |
| `P.mix` | 0.5 | FUNCTIONS | MARS ⇄ CHAIN |
| `CONTRACT_ADDRESS` | `0x50d0824346A11a5C68a59DC7Cc701c3c07dA6C12` | i18n | `$SEIS` on Elysium |
| `TOKEN_URL` | `https://montramarkets.xyz/token/0x50d0…6c12` | i18n | `$SEIS` button target |

---

## 19. Version history

| Version | Change |
|---|---|
| V11 | Sets: six arrangements × role swaps |
| V15–V16 | Mariner arrangement; PLAY NOW |
| V19 | Sets open on Mariner |
| V22 | WebKit/iOS audio start: synchronous resampling, unlock, interruption handling |
| V24 · EVENT 24 | Elysium chain features: X, `$SEIS`, Chain ID, CA |
| ELYSIUM CHAIN v1.1 | Standalone chain-only instrument: RPC feed, chain REASON, batch cycle, helicorder |
| V25 | Chain joins the marsquake band: six performers, engines A–D, MIX, views Split / Weather / Mars / Chain / Drum, Hybrid default |
| V26 | V24 favicon restored; `$SEIS` → Montra page for the new CA; Chain ID links to stats; README Original + Onchain; no buffering or finalized-block notices; one PLAY button; MiniSEED drop window removed |
| **v26-2** | README rewritten as one combined text, with Wikipedia links for InSight and Elysium Mons |

---

## 20. Credits and data

- **Concept, composition, code:** SHOOK (@ALLSH00K) · SE1STR0N1CA · seis.monster lineage · [sos.allshookup.org](https://sos.allshookup.org)
- **Seismic data:** InSight SEIS (PDS, network XB, station ELYSE)
- **Topography:** MOLA via the MarsTopo719 model, SHTOOLS (M. Wieczorek)
- **Chain data:** the Elysium network by Kinetiq, public RPC
- **Technology:** Web Audio API, Canvas 2D

Released under the **MIT License**.
