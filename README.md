# BotArena — a replayable duel arena for autonomous bots

A complete, playable browser app where two bot strategies bid on delivery orders,
with deterministic replays, a leaderboard and a version comparison.

## How to open

Open `game/index.html` in desktop Chrome. No build step, no server, no network
request — everything (engine, bots, UI) is in that one static file.

## The discipline: sealed-bid delivery orders

- A duel has exactly **30 delivery orders**. Each needs **1–5 capacity units**
  and has a price ceiling of **8–28 points**.
- Each bot starts with **24 capacity units**.
- On every order both bots see the order size, the price ceiling and their own
  remaining capacity, then submit one hidden integer bid, or pass.
- A bid is valid only if it is **above the bot's cost** (3 points per capacity
  unit), **not above the price ceiling**, and the bot has enough capacity left.
- The **lowest valid bid wins**; equal bids go to the fixed seat priority.
- The winner spends the capacity and earns its own bid minus its cost.
- Every order sequence is played **twice with the seats swapped**. Higher total
  score wins the duel; equal totals are a draw.

## Screens

1. **Arena / live duel** — choose bot A, bot B and a seed; play order by order
   with both bids, the winner, capacity left and running score; play, pause,
   step forward and back.
2. **Replay** — open any finished duel from its seed, step through every order,
   see why each order was won or lost. Seed and duel-log hash are shown.
3. **Leaderboard** — round-robin of all built-in bots (each pair, both seat
   orders), wins/draws/losses, league points (3 per win, 1 per draw), average score.
4. **Version comparison** — run version X and version Y against the same three
   opponents on the same seeds; see the score difference and every order where
   the result changed.
5. **Developer page** — the bot interface plus JSON export/import of a full duel
   log (import re-runs the seed and verifies the hash).

## Determinism

Same seed + same two bots = exactly the same duel log, every time. Orders and
the seeded bot use a mulberry32 PRNG; the log carries an FNV-1a hash shown on
the arena and replay screens.

## Bot interface

A bot is a JavaScript function that receives the visible state and returns an
integer bid, or `null` to pass:

```js
// state = { orderIndex, ordersLeft, size, ceiling, cost,
//           myCapacity, oppCapacity, myScore, oppScore, seat, rng }
function myBot(state) {
  if (state.size > state.myCapacity) return null;
  const bid = state.cost + 2;
  return bid <= state.ceiling ? bid : null;
}
```

## Built-in bots (all deterministic)

- **Sprint** — bids cost+1, wins volume, thin margin.
- **Sprint v2** — cost+2 early, cost+1 late.
- **Marge** — bids for margin (~1.9× cost, capped at ceiling).
- **Taktik** — adapts margin to remaining capacity and orders left.
- **Taktik v2** — adapts margin to capacity-per-order ratio.
- **Zufall-fix** — seeded pseudo-random bids (same seed, same bids).

## How to add a bot

In `game/index.html`, add an entry to the `BOTS` object:

```js
"MyBot": state => { /* return integer bid or null */ }
```

It immediately appears in every bot selector, the leaderboard and the
version comparison. Keep it deterministic: use `state.rng()` for randomness,
never `Math.random()`.

## Repository layout

- `game/index.html` — the app (open directly).
- `main.ts` — Node 22 script that writes `game/`, `screenshots/` and
  `dossier.json` to `/output` (kit requirement). Run: `node main.ts`
  (Node 22+ strips types natively; no dependencies).
- `screenshots/` — live duel, replay, leaderboard, version comparison.
- `dossier.json` — entry metadata.
- `LICENSE` — MIT.
