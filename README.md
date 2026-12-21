# RustDesk pointer inertia lab

Live: https://nathanfunk.github.io/rustdesk-inertia-lab/

A single-file, dependency-free web page for feeling and tuning trackpad-mode **pointer inertia**
("flick → glide") for remote desktops.

Context:
- Discussion: https://github.com/rustdesk/rustdesk/discussions/14201 (Adjustable client-side mouse acceleration / glide behavior)
- Closed PR with the original implementation: https://github.com/rustdesk/rustdesk/pull/17207

## Run locally

```bash
cd rustdesk-inertia-lab
python3 -m http.server 8080
# open http://localhost:8080/
```

Everything is local — no requests leave the browser. All settings live in the URL query string,
so a shared link reproduces exact parameters.

## What it does

- A simulated 1920×1080 remote desktop with a pointer and a motion trail.
- **Autotune — the interactive game that finds your best settings.** It runs a Fitts-style "next-up"
  target drill: the active target is a solid ring, the *next* target is a dashed ghost (no reaction-time
  hunt — click the solid one and the ghost becomes active; the ring brightens with a halo when the pointer
  is inside it). A small countdown number — targets left to click — is shown on the active target only
  (inside the ring when it fits, otherwise just above it; ~8–11 CSS px so it stays secondary); the ghost
  carries no number, and when the active target is the last one there is **no ghost**. Targets: 32/64/128 px
  remote, distance bands near/mixed/far, 8/12/16 targets per round, 1–3 rounds per setting.
  - **Adaptive search**: a compass/pattern search over *glide time* (log-scaled: exp τ 40–400 ms or quad
    T 100–800 ms) and *acceleration strength* (0–100 %, 0 = off), starting from your current settings as
    the baseline. One run searches **both glide shapes automatically** (the starting family's phase first,
    then the other family from its canonical base) — about 6 settings per shape, ranked together. After
    each setting it probes ±step along each axis from the best point found so far in that phase (step
    shrinks when a full pass finds nothing better). If the best result sits at the **top of the glide
    range**, the search doubles the range (τ up to 3200 ms, twice) and keeps going rather than stopping
    at the ceiling.
  - **Add-on probes** — after the two glide-shape phases the search tests five boundary knobs of the
    winning shape one at a time on top of the best setting (1 round each): **linear accel ramp**
    (libinput's linear profile instead of the smoothstep ramp: `ac=1`), **glide cap 3000 px/s** (was 1500,
    so the hardest flicks can glide further), **pause tolerance 90 ms** (was 55, still starts a glide when
    the lift comes a little after the movement), **accel starts at 90 px/s** (was 180), **glide floor
    450 px/s** (was 650, more gentle swipes glide). A probe is skipped when it is a no-op for the base.
    (Batch 1 mechanisms — slow-speed precision gain, flick velocity tracker 80 ms, 1€ adaptive smoothing,
    pointer speed ×1.25 — were probed in the field and all lost or tied, so they are off by default; the
    params `pr/pg/pw`, `vw`, `eu/ef/eb` remain. Sources: libinput pointer acceleration docs
    https://wayland.freedesktop.org/libinput/doc/latest/pointer-acceleration.html; 1€ filter
    https://gery.casiez.net/publications/CHI2012-casiez.pdf.)
  - **Rematch (noise check)** — on the *Autotune complete* card, **Rematch — A/B test** compares two
    settings head to head: pick A and B (best, runner-up, baseline, PR #17207 defaults, current) and 4–10
    rounds per setting (default 8 = 64 targets each). Rounds alternate A, B, A, B… in one session so
    warm-up and drift hit both equally, each still announced on a card. The result gives the mean
    per-round score for both, the paired difference with a **95 % confidence interval**, rounds won
    (A/B), a sign-test p-value, and a verdict — *outside the noise* (CI excludes 0), *no difference*
    (CI inside ±5 %), or *inconclusive*. Copyable like the summary. Rule of thumb: 8 rounds each can
    resolve a ~15 % difference; a single autotune eval (16 targets) cannot (its own SE is ~10–12 %).
  - **Always tells you first**: before every round a card over the screen names the exact setting
    (e.g. `exp τ 149 ms · no accel`), whether it's your baseline or "testing a longer glide / more
    acceleration than the best so far (…)", and waits for **Start round**. **Stop autotune** ends the
    search early and applies the best result so far.
  - **Score** = throughput (bits/s = mean ID / median time, ID = log2(D/W + 1)) × hit rate ×
    (1 − 0.35 × overshoot rate). Overshoot is penalised because a pointer that sails past the target and
    comes back is the main "feels wrong" symptom of too much glide; ranking lines show overshoot % when non-zero.
    Live metrics per round also include median time, misses/100, overshoot, path efficiency
    (distance travelled ÷ straight-line distance) and swipes per target.
  - **Finish**: best settings are applied to the pointer; a card lists every setting tried, ranked.
    **Copy summary** produces a Discord-sized text block (~1500 chars, under the 2000 limit): best line,
    baseline line, per-shape best, add-on probe lines when run, test design, top-5 ranking, and the share
    link. From that card **Rematch — A/B test** (below) can start a paired retest. `Copy report` has the
    long-form data.
- **Progress + scoreboard** — while a round is live a pill at the top of the screen shows
  `Setting 3 · round 1/2 · Target 4 of 8` with a progress bar. Every finished round is added to a
  per-setting scoreboard (localStorage, persists across sessions): rounds, avg bits/s, median time,
  misses/100, overshoot %, ranked best-first. The **Scores** button shows it any time; Clear scores
  empties it. Settings that match a preset show its name, otherwise the parameter values.
- The screen **is** the trackpad: drag with a mouse or swipe with a finger anywhere on the remote
  screen area; lift to trigger the glide. Tap there (or press Space) to click at the pointer.
  `R` resets the pointer. On phones the stage is taller than the 16:9 picture (letterboxed) so there
  is thumb room around the screen; instructions are shown as an overlay until the first touch.
  iOS long-press text selection is suppressed on the stage (`user-select: none` / `touch-callout: none`
  page-wide, plus a single-touch `touchstart` preventDefault on the stage and no-op `touchend`/`click`
  handling; overlay buttons and text fields are excluded so they still work) so the magnifier/loupe
  doesn't pop up over the pointer during a drag.
- **Glide models**
  - `quad` — the RustDesk PR #17207 model: on lift, `D = clamp(v − glideFloor, 0, glideCap) × T / glideDivisor`
    CSS px, `T = glideStrength × 10 ms`, progress `1 − (1 − t/T)²` (constant deceleration, ease-out quad).
  - `exp` — exponential (viscous drag) decay: `v(t) = v₀·e^(−t/τ)`, `D = v₀·τ`; stops below `expMin`.
    iOS UIScrollView `.normal = 0.998/ms` ⇒ τ = 499.5 ms; `.fast = 0.99/ms` ⇒ τ = 99.5 ms.
  - `off` — no glide (baseline).
- **Acceleration** — finger speed → pointer gain, a smoothstep from `accelFloor` to
  `accelFloor + accelRange`, max gain `1 + accelMax × accelStrength/100` (PR default: 2.3, strength 50 → ≤2.15×).
- **Gating** — finger speed is an EMA (attack 16 ms / release 24 ms, cap 1600 px/s, reset after an
  >80 ms gap); a glide only starts if the last move was within `staleMs` (55 ms) and speed > `glideFloor` (650 px/s).
  Any touch cancels the glide instantly.
- **Units** — all thresholds are CSS px/s of finger travel, as in the PR. Remote movement is
  `CSS px × 1920 / displayedWidth × pointer speed` (display-proportional by default).

Presets: iOS `.fast` (default, τ = 99.5 ms), iOS `.normal`, PR #17207 as proposed,
PR #17207 + gentle glide, PR #17207 glide only, and the no-inertia baseline.

## Reporting

After an autotune run, hit **Copy summary** — it produces a short text block (best setting, baseline,
test design, top-5 ranking, link) sized to fit in a GitHub/Discord comment. After a rematch, **Copy
result** gives the paired A/B verdict (mean round scores, 95 % CI, sign test). **Copy share link** gives a
URL that reproduces the exact parameters. **Copy report** is the long-form version (every run,
per-setting aggregates, autotune summary). Include device model and whether you used a phone screen or a
laptop trackpad.
