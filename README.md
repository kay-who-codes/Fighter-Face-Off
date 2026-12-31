# Face-Off — Build Your Fighter

A completely unreasonable fight club. Draw a contender, slap on two absurd plot twists, and then defend the indefensible.

## What it is

Face-Off is a lightweight, installable web app (PWA) for parties and groups. Players build a fighter from random cards:

- **1 character** (e.g. *"A retired pirate"*, *"A sentient robot vacuum"*)
- **2 attributes** (e.g. *"Has laser eyes"*, *"Can only communicate by yodeling"*)

The result is a monstrosity like *"A retired pirate who has laser eyes and can only communicate by yodeling"* — and your job is to argue why they'd win.

## Features

- **60 characters + 60 attributes** in the base decks, plus 10 blank custom cards for writing your own
- **Two play formats**
  - *One device per player* — everyone builds on their own phone
  - *Pass the device* — one phone, secret hands, big reveal (2–6 fighters)
- **Optional chaos rules** — 20 absurd modifiers (e.g. *"Every 30 seconds, gravity reverses"*, *"The audience is entirely composed of angry pensioners"*)
- **Secret Edition foil cards** — rare draws (~2.5% chance) for a little extra drama
- **Swap mechanic** — once per hand, trade your selected cards for fresh ones
- **Edit fighter** — rewrite the final fighter text before revealing it
- **Reveal showdown** — a main-event ticket overlay that presents each fighter one at a time
- **Installable PWA** — add to home screen on iOS/Android/desktop; works offline via service worker
- **Keyboard accessible** — cards are focusable, Enter/Space to select, Escape closes the reveal

## How to play

1. Pick a **fight format** (solo or pass-the-device).
2. In pass-the-device mode, choose **how many fighters** (2–6).
3. Optionally toggle **chaos rules** and draw a shared rule number.
4. From your hand, select **1 character** and **2 attributes**.
5. Tap **Reveal my fighter** (or **Lock in my fighter** in pass mode).
6. In pass mode, hand the device to the next player and repeat.
7. When everyone is locked in, **reveal the fighters** one by one and let the arguing begin.

## Running it

No build step. Just open `index.html` in a browser.

For full PWA features (install prompt, offline caching), serve the folder over **HTTPS** or **localhost**:

```bash
# any static server works, e.g.
python3 -m http.server 8000
# then visit http://localhost:8000
