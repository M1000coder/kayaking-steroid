# 🛶 Kayaking Steroid

**River time, paddle power and trip loads planned.**

Built for kayakers and paddlers: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Trip log** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Kayaking Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Trip time: Distance (km) = 18, Speed (km/h) = 6 → **3.00 hours**
- Downstream speed: Paddle speed (km/h) = 6, Current (km/h) = 2 → **8.00 km/h**
- Upstream time: Distance (km) = 12, Paddle (km/h) = 6, Current (km/h) = 2 → **3.00 hours**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/kayaking-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Trip log board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Trip time** (hours)
- **Downstream speed** (km/h)
- **Upstream time** (hours)
- **Calories paddling** (kcal)
- **Payload margin** (kg)
- **Water needed** (L)
- **Paddle strokes** (strokes)
- **Shuttle cost split** (€)
- **Wind drift estimate** (m)
- **Boat cost per trip** (€)
- **Average speed needed** (km/h)
- **Group pace gap** (min)

## Honest limits

- Planning estimates only: conditions, bodies and gear vary — check local rules, weather and safety guidance, and stop if anything hurts or feels unsafe.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
