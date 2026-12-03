# London to Singapore: v1 plan

Build plan for v1. What the game is lives in [docs/spec.md](docs/spec.md).

## Status

- [x] Spec fixes: economy, a real trade-off at every branch, par, day cap, consistency. All applied to the spec.
- [ ] Build: step 1 (engine skeleton) done, awaiting review

## Build order

Each step ends with the game still running, plus a short summary and a stop for review.

1. **Engine skeleton:** load JSON, game state, scene rendering, choices, stats, day counter, win/lose screens.
2. **Checks and setup:** d20 system and skills; character and skill selection screen.
3. **Map:** route selection with costs and requirements (visa/skill/item).
4. **Encounters:** weighted random encounter system with a seeded RNG.
5. **Balance simulator:** `?sim=N` mode. Reports win rate, under-par rate, days and money (average and spread), how often players get stranded, and how often each path is taken. Tune against the balance targets in the spec.
6. **Content:** London (tutorial), Paris, and one full branch first; re-run the simulator; then the remaining cities. The engine ships with stub data and `docs/data-format.md` so content can be written without reading code.
7. **Art:** Pillow portrait script (`tools/portrait.py`) and the basic visual theme.
8. **Local best scores:** saved in localStorage, showing days and whether the run was under par.

## Repo layout (target)

```
index.html          # game, engine, data, sim mode
tools/portrait.py   # photo -> 32x32 dithered PNG -> base64
docs/spec.md        # what the game is
docs/data-format.md # how to write content
PLAN.md
CHANGELOG.md        # keepachangelog format
README.md
```

## Known limitations

- Claude can't open or click the game in a browser here, so layout and feel need human playtesting after each step. The game logic can be checked headlessly.
- Simulator numbers only mean something once real content exists.
