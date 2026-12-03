# London to Singapore: v1 spec

Story-led, DnD-style 8-bit browser game. Player travels London to Singapore by public transport, Amazing Race style. Solo play. v1 is a playable proof of concept, not a polished product.

## Build principles

- Single `index.html` (HTML + CSS + JS inline). No build step, no framework, no external assets.
- All story, cities, routes, events and skills live in JSON data. The engine is small and contains no story text.
- Prefer simple and readable over clever. Keep functions short.
- Work in small steps. After each step, make sure the game still runs, then stop and summarise.
- Do not add features outside this spec. Ask first.

## Architecture

- **Pure game logic, separate from rendering.** Rules are pure functions, e.g. `applyChoice(state, choice, rng) -> state`. The UI only reads state and dispatches choices.
- **Inline data.** JSON lives in `<script type="application/json">` blocks, since `fetch()` of local files is blocked under `file://`.
- **Simulator mode.** `index.html?sim=N` runs N seeded headless runs with scripted players (random and greedy) and logs a balance report to the console. It reuses the same logic; no second codebase.

## Core loop

1. Arrive in a city and show its scene (text plus pixel backdrop).
2. Player picks from 2-4 choices.
3. Choices with risk resolve with a d20 roll: `d20 + skill bonus >= DC` means success.
4. Outcomes change stats, inventory, flags and the day counter.
5. Player opens the map and picks a route to the next city.
6. Route travel costs days and money and may trigger a random encounter.
7. Repeat until Singapore (win). A stat at 0 triggers its crisis (see Crisis and game over).

## Stats and rules

| Stat | Start | Notes |
|---|---|---|
| Health | 10 | At 0 triggers the hospital crisis |
| Money | 1000 | At 0 triggers the stranded loop |
| Sanity | 10 | At 0 triggers a breakdown |
| Day | 1 | Increments on travel and rest. Final day count is the score (lower is better) |

- Inventory and flags: tickets, visas and key items are flags/items, not stats. Some routes require a visa flag.
- Win: reach Singapore. Score is days taken.
- **Par: 25 days.** Finishing at or under par is the real goal. The summary screen shows days vs par.
- Leaderboard: v1 stores best scores locally (localStorage), with an under-par marker. Online leaderboard is v2.

## Crisis and game over

Design goal: losing is rare and almost always comes from a string of bad choices, not one bad roll. Failure should be funny and costly, not fatal. Beating par is the challenge; reaching Singapore is expected.

- **Health 0 (hospital):** player loses 2-4 days and some money, health resets to 5. Happens at most twice per run; a third time ends the run.
- **Sanity 0 (breakdown):** player loses 1-2 days, sanity resets to 5, and gains a harmless quirk flag (e.g. "Talks to pigeons") that adds flavour text or a small modifier.
- **Money 0 (stranded):** the stranded loop starts.
  - Stranded loop: each day the player picks one of: sell an item, do an odd job (busk, wash dishes, teach English, translate, fix a bike), or ask a stranger for help. Jobs use skill checks and pay small amounts. Each action costs a day, so being stranded hurts the score without ending the run.
  - Run ends only if the player is stranded, has nothing left to sell, and fails 3 odd jobs in a row.
- **Day cap:** run ends at day 45. Travel alone takes 14-20 days, so this only catches runs that have gone badly wrong.
- Game over screen is a funny summary, not a punishment (see Tone and playability).

## Tone and playability

- Tone: light, warm, funny, with travel realism. Think affectionate travel diary, not grim survival. Dangers are cartoonish (a goat steals your ticket, not a gun).
- Keep scenes short: 40-80 words of text, 2-3 choices, almost never 4.
- Target run length: 15-25 minutes for a full win. A run visits 7-8 of the 10 cities, about 2-3 minutes each.
- Always-visible HUD: health, money, sanity, day (with par), current city, active skills.
- Mobile-friendly: tap targets, no hover-only UI, readable at phone width.
- London is the tutorial city: teaches choices, d20 checks and the map with low stakes.
- Show the d20 roll visibly (small dice animation or number flash) so chance feels fair.
- End-of-run summary with funny stats (days vs par, cities visited, food poisonings, items sold, quirks gained) that is easy to screenshot and share.

## Balance targets

Measured with the simulator, then confirmed by playtesting.

| Metric | Target |
|---|---|
| Reach Singapore | ≥ 90% of runs |
| Finish under par (casual player) | 50-70% of runs |
| Stranded at least once | 20-40% of runs |
| Most-picked Paris branch | < 50% of runs |
| Typical full-run days | 18-30 |

## Characters and skills

- Player chooses one of two characters at start (portraits are generated from photos, see Art). Characters are cosmetic in v1.
- Player picks 2 skills from the list below at the start. Skills are fixed for the run.
- A skill gives +3 to relevant d20 checks and can unlock choices, routes or NPC interactions.

| Skill | Example effects |
|---|---|
| Cook | Reduces food poisoning chance; unlocks street-food options |
| Haggler | Cheaper tickets; better odds in markets |
| Linguist | Unlocks local contacts and dialogue options |
| Navigator | Reveals hidden shortcuts; avoids getting lost |
| Hardy | Reduces health loss from hazards |
| Charmer | Better odds with officials and strangers; unlocks favours |

No levelling, no skill tree in v1.

## World and map

- Real route network with artistic license. Dangers are exaggerated for tone (cartoonish, not graphic). Visas, border crossings and ticket costs should feel realistic.
- Geopolitics rules for v1: Russia and Central Asia are playable (Trans-Siberian and Silk Road style adventures). Ukraine is excluded because of the war; routes never pass through it. Treat the Russia leg as a fictionalised, tongue-in-cheek journey, not real travel advice. Other closed or dangerous regions can be skipped or adapted as needed.
- v1 target: 10 cities as nodes, 1-2 exits per city as edges. Every edge in the graph below should have content.
- Map view: node-and-edge pixel map showing the current city, visited cities and available routes with cost in days and money.
- Each route has: from, to, mode (train/bus/ferry/flight), days, cost, requirements (visa/skill/item), risk level, encounter pool, and a `fictionalised` flag.
- v1 route graph: 10 cities, 12 routes, 6 distinct paths. Days and costs are balance numbers for the simulator to tune, not real fares. Real-world availability is unverified.

| From | To | Mode | Days | Cost |
|---|---|---|---|---|
| London | Paris | Eurostar | 1 | 120 |
| Paris | Moscow | Train | 3 | 200 |
| Paris | Istanbul | Flight or train | 2 | 180 |
| Moscow | Irkutsk | Trans-Siberian | 5 | 100 |
| Moscow | Almaty | Train (cross-link) | 4 | 80 |
| Istanbul | Almaty | Flight or overland | 3 | 160 |
| Irkutsk | Beijing | Train via Mongolia | 3 | 50 |
| Almaty | Beijing | Train or bus | 3 | 120 |
| Beijing | Vientiane | China-Laos rail | 3 | 110 |
| Beijing | Bangkok | Flight (expensive shortcut) | 1 | 350 |
| Vientiane | Bangkok | Train and border | 1 | 40 |
| Bangkok | Singapore | Train or bus | 4 | 130 |

- Every branch trades days against money, so no path always wins:

  | Paris to Beijing | Days | Cost |
  |---|---|---|
  | Istanbul → Almaty | 8 | 460 |
  | Moscow → Almaty | 10 | 400 |
  | Moscow → Irkutsk | 11 | 350 |

  | Beijing to Bangkok | Days | Cost |
  |---|---|---|
  | Vientiane rail | 4 | 150 |
  | Flight | 1 | 350 |

- Full-route ticket totals range from 750 (Trans-Siberian, then the Laos railway) to 1,060 (Istanbul, then the flight). Starting money of 1,000 leaves a small buffer on cheap routes. The fastest route forces you to earn money on the way.
- The Trans-Siberian is slowest and cheapest, and gets the richest content and items, so the slow route is also the fun one.
- Cities: London, Paris, Moscow, Irkutsk, Istanbul, Almaty, Beijing, Vientiane, Bangkok, Singapore.

## Content budget

- About 45 scenes across 10 cities. London and Singapore are lighter; cities where the route branches are heavier.
- 24+ random encounters.

## Replayability

- Encounters are tagged by region (Europe, Russia, Central Asia, China, SE Asia) and mode of transport (NPCs, scams, delays, kind strangers, food, weather). Pools are shared by region so content goes further.
- Each route draws from its pool with weighted randomness, so the same route plays differently each time.
- Seed the RNG so runs can be reproduced for debugging and simulation.

## Data shapes (sketch)

```json
{
  "cities": { "paris": { "name": "Paris", "x": 120, "y": 80, "scenes": ["paris_arrival"], "exits": ["istanbul_train"] } },
  "routes": { "istanbul_train": { "from": "paris", "to": "istanbul", "mode": "train", "days": 2, "cost": 180, "requires": [], "risk": "low", "fictionalised": false, "encounters": ["europe_train"] } },
  "scenes": { "paris_arrival": { "text": "...", "choices": [ { "label": "...", "check": { "skill": "linguist", "dc": 12 }, "success": { "next": "...", "effects": { "money": -10 } }, "fail": { "next": "...", "effects": { "health": -2 } } } ] } },
  "encounters": { "europe_train": [ { "weight": 3, "scene": "..." } ] },
  "skills": { "cook": { "bonus": 3, "tags": ["food"] } },
  "rules": { "start": { "health": 10, "money": 1000, "sanity": 10 }, "par": 25, "dayCap": 45 }
}
```

## Art (v1)

- Pixel-style backdrops drawn with canvas or CSS; keep simple.
- Character portraits: a Python (Pillow) script (`tools/portrait.py`) that downsizes provided photos to ~32x32, quantises to a 16-colour palette and applies dithering. Output PNG, then embed as base64 in the HTML. Use only photos of people who have consented, and keep source photos out of the repo.
- Fixed retro palette and a pixel font (embed as base64 or use a system monospace fallback).
- No real brand logos.

## Out of scope for v1 (v2+)

Music and sound, co-op, levelling and skill tree, online leaderboard, polished art, rival teams, save and load beyond best score.

## Open questions

- Is a par of 25 days right, or should par be different for each path?
- Which route legs are marked as fictionalised (Paris → Moscow especially)?
- How many odd jobs and sellable items does the stranded loop need to be fun rather than grindy? The simulator's stranded rate will tell us.
