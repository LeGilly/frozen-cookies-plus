# Benchmark (changing how FC chooses purchases)

Any change to how purchases are chosen is measured before it ships: `npm run bench` (or
`node tools/benchmark.mjs --variants=base,cm --seeds=3 --scenarios=fresh,ascended --hours=1`).
Give the owner a time estimate before starting a long run.

## How it works

- It fast-forwards the real game in a headless browser: the game loop and timers are stopped, the
  clock and randomness are replaced, then `Game.Logic()` and FC's `autoCookie()` run frame by frame at
  5 fps, with no clicking. It reports cookies baked at checkpoints and the gain of each variant vs the first.
- Runs are reproducible: same seed, same result. Golden cookies, reindeer and the grandmapocalypse draw
  from their own random streams, so every variant meets the same golden cookies.
- Variants live in `tools/bench-driver.js` (`variants`). Scenarios: `fresh` (new save, 4 h) and
  `ascended` (10,000 prestige levels and the heavenly upgrades up to 1e6 chips, 1–2 h).
- Speed: about 100 s per 4 game-hours on a fresh save; the first minutes after an ascension are slow
  (FC recalculates after every one of hundreds of purchases, ~190 ms each).
- The `ascended` scenario is chaotic: changing one purchase can send a run on a different path (±50%),
  so use 8+ seeds there and look at medians. The `fresh` scenario is stable with 3 seeds.

## Results so far (2026-11-22)

| Variant | fresh 30 min / 1 h / 2 h / 4 h | ascended 30 min (8 seeds) | Shipped |
|---|---|---|---|
| `cm`: Cookie Monster's payback period | +52% / +16% / +5% / +1.2% | −9% (noise) | Before the first ascension only (`fcp_scoring.js`) |
| `recalc`: FC's formula, recalculated every 5 s | 0% everywhere | 0% | No (no effect) |
| `achiev`: count achievements a purchase earns | 0 / 0 / −0.7% / −1.4% | noise | No |
| `bundle`: achiev + "buy to the next building achievement" | 0 / 0 / −0.5% / −0.5% | not run | No |

First ascension timing (1.7.0): `node tools/benchmark.mjs --variants=shipped --seeds=1 --scenarios=fresh --hours=24 --every=3600 --clicks=40`
(about 20 minutes). Prestige levels on a new save: 27 at 12 h, 192 at 20 h, 422 at 24 h; levels per hour were
still rising (9.6/h at 20 h, 17.6/h at 24 h), so ascending earlier earns fewer levels per hour of play.
Hence `FCP.FIRST_ASCEND_LEVELS = 440`.

## Late-game scenario (work in progress since 1.10.0, broken)

`--scenarios=lategame --variants=recommended,doublecast,consistency --clicks=40` starts mid-run with
10 million prestige, the minigames (Wizard towers at level 10), a trained dragon, and runs FC's timed actions
(spells, Pantheon, Godzamok, Golden switch, FC+ tasks) in virtual time. One game hour takes about 25 s.
`--walllimit=N` stops a run after N real seconds.

Fix first, before trusting any result:

1. Golden cookies (and reindeer) come far too rarely: 2 per game hour instead of ~20. Likely their timers are
   set in frames at 30 fps before the benchmark switches to 5 fps; also check that FC's Golden switch isn't
   left on in the late-game settings.
2. Some runs hung for over 10 minutes, reason not found. To find it: pause the page with the Chrome debugger
   (CDP `Debugger.pause`) during a hang and read the call stack. `--walllimit=N` doesn't help when a single
   frame hangs.

## Open questions (once it works)

- **Combos:** variants `recommended`, `doublecast`, `consistency`, about 6 seeds × 8 game hours, `--clicks=40`
  (about an hour in total).
- **Seasons:** Christmas vs Business Day as the resting season. Smart season (1.12.7) picks by income from
  the numbers in GAME_NOTES.md; not measured.
- **Wrinklers:** after Elder Pact, FC pledges whenever it rates it worth it (golden cookies instead of wrath
  cookies), so most of each run has no wrinklers. Compare with never pledging and farming wrinklers
  (10 wrinklers multiply output several times, but FC's auto-wrinkler pops them often). Variants: FC pledging
  (now), no pledging + FC popping, no pledging + popping only at ascension.

## Combo plan (after the benchmark)

1. Sugar frenzy (×3 for an hour, one lump, once per ascension): use it in the last hour before the expected
   ascension (smart ascension knows when), or during a big combo inside that window.
2. Aura swaps only for a predicted Force the Hand of Fate combo. Swap cost is 2 top buildings, bounded by
   2 × (P + 0.15 × E) (P = price of the next one, E = the combo's payout); swap only when the extra payout
   beats that.
3. Combo-aware magic: hold magic for a known-good spell until a natural Frenzy + Building special, lump
   refill when it saves a big combo.
4. Maybe: Elder frenzy combos with Godzamok, garden plants for golden cookies.
