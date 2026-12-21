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

- A simulated 1920×1080 remote desktop with a pointer, a motion trail and a target drill
  (8 targets; measures median/mean time, swipes per target, misses).
- The screen **is** the trackpad: drag with a mouse or swipe with a finger anywhere on the remote
  screen area; lift to trigger the glide. Tap there (or press Space) to click at the pointer.
  `R` resets the pointer. On phones the stage is taller than the 16:9 picture (letterboxed) so there
  is thumb room around the screen; instructions are shown as an overlay until the first touch.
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

Use **Copy share link** (the URL encodes every parameter) and **Copy report** (settings + drill numbers +
user-agent) and paste both into the discussion thread. Include device model and whether the trackpad
used was a phone screen or a laptop trackpad.
