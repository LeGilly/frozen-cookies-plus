# Maintaining Frozen Cookies Plus

> **Start with the hub's [`MAINTAINING.md`](https://github.com/LeGilly/LeGilly.github.io/blob/main/MAINTAINING.md)**
> (repo `LeGilly.github.io`), including its "Game mods" section. This file only covers what's specific to
> Frozen Cookies Plus.

Also read: [`docs/GAME_NOTES.md`](docs/GAME_NOTES.md) (game and FC mechanics verified in the code, with
the surprises found so far), [`docs/BENCHMARK.md`](docs/BENCHMARK.md) (before changing how FC chooses
purchases) and [`TODO.md`](TODO.md) (where work stands and what comes next).

## How the owner works on FC+

- He plays with it on Steam and reports what he sees, usually with a screenshot of the infobox, the store or
  a tooltip. Read the screenshot carefully before answering: most reports are "does this look right?", and
  the answer can be a bug nobody asked about.
- He often asks "why does it do X?" or "is it worth it?" before deciding. Answer from the game code
  (`.game/main.js` and the minigame files): several of his assumptions and several of ours turned out wrong
  (see GAME_NOTES.md).
- When an option or behaviour changes, update `README.md` too, and run the whole suite before giving the
  commit summary.
- **His preferences for the bot's behaviour** (consistent over many sessions):
  - Replicate the in-game rules even where the code would allow more (e.g. only level a building you own).
  - Patience beats waste for rare resources: wait for the right sugar lump target, let a nearly finished
    goal finish (hold extension), don't cut a run short of a one-time goal.
  - He wants **every achievement and every upgrade** eventually (a complete save), so one-time goals that
    only count within a run deserve a hold before ascending.
  - Performance matters when income bursts (burst buying buys up to 100 units per purchase).
  - Everything FC+ does should be visible in the infobox, briefly: he asked for shorter lines rather than
    collapsible sections.
  - Options are switched on by **Apply recommended options** (a button, not a toggle); new options default
    to off and Recommended turns them on.

## Layout

| Path | What it is |
|---|---|
| `frozen_cookies.js` | Loader: version (`version`), game versions (`steamGameVersion`, `lastCompatibleVersion`), file load order |
| `src/fc_*.js`, `src/cc_upgrade_prerequisites.js` | Upstream Frozen Cookies (erbkaiser's fork, erb-2.052.8), **unmodified** |
| `src/fcp_core.js` | Plus: new options in the FC menu (with their `recommended` values), scheduler (wraps `FCStart`), shared helpers (see Rules for the code), achievement tracker in the menu |
| `src/fcp_achievements.js` | Achievement Hunter (wrinkler poking every 700 ms, protected from FC's popping; popping wrinklers as they come out until 200 this run, `FCP.popWrinklers`; the gift for No time like the present; Fading luck: one naturally spawned golden cookie kept from FC's loop (`FCP.fading`, wraps `Game.shimmer.prototype.pop` and `autoCookie`) and clicked in its last second), Elder Pledge (buys Elder Pact, then 10 pledges a run by cycling Pledge → Covenant → Revoke, then the Covenant left on unless `FCP.wrinklersWanted()`), challenge runs (Born Again: Neverclick, Speed baking, Hardcore; wraps `Game.Ascend`, `Game.Reincarnate`, `fcClickCookie`), tracker categories; with the Elder Pledge option, FC's autobuy is kept off the Pledge, Covenant and Revoke (wraps `isUnavailable`) |
| `src/fcp_bankrules.js` | Bank rules: wraps `autoGSBuy`, `autoGodzamokAction`, `autoEasterAction`, `autoHalloweenAction`, `buyOtherUpgrades` (with `Game.Upgrade.prototype.buy`) and `isRewardCookie`. Loaded before fcp_bankwatch.js so the bank watcher sees the wrapped versions |
| `src/fcp_dragon.js` | Smart dragon auras: tries each pair of known auras with `Game.CalculateGains()` (with `Game.Win` stubbed so nothing is won from a pair not worn), switches by setting `Game.dragonAura`/`dragonAura2` and sacrificing one top building, as the game's confirm button does, without opening the prompt. Wraps `Game.UpgradeDragon` to close the dragon menu it opens when it was closed before, and FC's `autoDragonAura0Action`/`autoDragonAura1Action` |
| `src/fcp_ascend.js` | Smart ascension: when to ascend (440 levels the first time, then when prestige doubles), one-time goal holds (`FCP.ascendHolds`: research to One mind or Elder Pact by missing achievement or this run's pledges, `FCP.researchTarget`, `FCP.RESEARCH_GOALS`; `FCP.researchTick` buys the steps FC scores as no gain, 200 wrinkler pops, pledges, a new garden seed, 200 reindeer, Santa; `FCP.holdLeft`), the boot guard (`FCP.gameSettled`: minigames loaded and 15 s after start), `FCP.autoAscend(why)` (every ascension FC+ makes goes through it), the heavenly upgrade buyer (`FCP.heavenlyPriority`, wraps `Game.Reincarnate`), permanent upgrade slots (scored by effect × lateness), and the autoCookie wrapper that sets FC's own auto-ascend aside; no time limit: `FCP.liveHolds` drops a goal whose number (count, plant age) hasn't moved for `FCP.HOLD_STALL_HOURS`, kept per run in the `fcpHoldProgress` store |
| `src/fcp_bankwatch.js` | Why the golden cookie bank is below full. Wraps `Game.Spend`, `Game.Upgrade.prototype.buy`, each building's `buy`, `Game.storeBuyAll`, `Game.UpgradeSanta`, `Game.UpgradeDragon`, `autoCookie` and FC's actions that skip the bank (`autoGSBuy`, `buyOtherUpgrades`, season, dragon, bank office, Godzamok, reward cookies) to note what was bought and by whom. `FCP.addTask` files a task's spending under "FC+ (name)"; keeps a one-minute log of every spend (`FCP.spendLog`, `FCP.spentLately()`) for the infobox's "Spent last minute" line. FC+ names what it buys with `FCP.withSpend("spendItem", ...)` when the game's function doesn't say (stocks, brokers, seeds) |
| `src/fcp_shadow.js` | UI tricks, shadow achievements, the ascension marathon and the cheats. Check-frame tricks wrap `Game.Logic`: applied only on frames where `Game.T % (5*fps) == 0` and undone after the frame |
| `src/fcp_lumps.js` | Sugar lumps: minigames first (needs the building owned), then the minigame levels (Farm 9, Cursor 12 for the bank offices, Bank 10), then every building to 10 costliest down, then best CpS per lump once every building is owned |
| `src/fcp_market.js` | Stock trading: buys low, sells only above what was paid with fees (`FCP.stockPaid`), hires brokers when this run's volume pays for them (`FCP.brokerWorth`), stops buying and takes any profit within 2 hours of a smart ascension (`FCP.ascensionSoon`), since the market is wiped at ascension |
| `src/fcp_garden.js` | Garden breeder (recipes mirror the game's `M.getMuts`), harvest farming, the sacrifice. Rebuilds the plot from scratch every tick, so an emptied plot (ascension) needs nothing special; fertilizer while a new seed's plant grows (`FCP.newSeedGrowing`) |
| `src/fcp_bulk.js` | Smart bulk buy: decides the count of FC's building purchases, up to 100 whatever the store button shows (wraps `autoCookie` and `safeBuy`), within FC's own building limits (`FCP.fcLimit`, mirrors its `buildingStats` blacklist). Burst buying: more units and up to 10 extra purchases per autoCookie round when the spare cookies cover the next purchase 10 times; anything under 1% of the spare cookies (`FCP.BURST_CHEAP`) is bought without the value comparison and doesn't count towards the 10; achievement building caps: swaps FC's Mine/Factory/Wizard tower caps up to 700 while `buildingStats`, `autoGodzamokAction` and `autoCookie` run (`FCP.withLiftedCaps`), and keeps `restoreBuildingLimits` from selling towers |
| `src/fcp_upgrades.js` | Upgrade tracker: upgrades the run is missing for the game's "Upgrades unlocked" stat, grouped by where they come from (`FCP.upgradeSource`), shown in the FC menu and summed up in the infobox. Read-only |
| `src/fcp_scoring.js` | First-run scoring: Cookie Monster's payback period before the first ascension (wraps `purchaseEfficiency`). Research chain scoring wraps `upgradeStats`: chain upgrades are scored with the next research (toggled with `upgradeToggle` and put back) |
| `src/fcp_clicks.js` | Measured click speed (wraps `baseClickingCps`; not measured while `document.hidden`: the slowed timers aren't normal play); the shared click helpers: `FCP.autoclicking()`, `FCP.realClickRate()` (clicks/s really happening), `FCP.cookieRate()` (for estimates) |
| `src/fcp_insight.js` | Store insight: ratings from FC's `recommendationList`, store badges, tooltips (wraps building `tooltip` and `Game.crateTooltip`), income breakdown |
| `src/fcp_season.js` | Smart season: sets `FrozenCookies.defaultSeason` (FC visits seasons for their drops, then rests in it). Christmas while `FCP.christmasGoals()`, else the best of `FCP.seasonValues()` (reindeer vs golden cookies × Star upgrade), judged at wrath 0 with the Elder Pledge option and on a 30-minute average of the cookies held (`FCP.seasonBank`), 10% margin and at most one income-based change an hour (`fcpSeasonChange` store); after a Cookie storm's switch to Easter (wraps `autoEasterAction`), switches back to the season it left (`fcpStormReturn` store) |
| `src/fcp_infobox.js` | The infobox panel: HTML overlay above FC's wheel (wraps upstream `drawCircles`) |
| `vendor/` | jQuery 3.6.0, jQuery UI 1.12.1, underscore 1.8.3, jCanvas 20.1.1, jqPlot 1.0.9 + plugins (licenses alongside) |
| `tools/build.mjs` | Builds `Steam/FrozenCookiesPlus/` (info.txt + one `main.js` with everything inlined) and `dist/*.zip` |
| `tools/benchmark.mjs`, `tools/bench-driver.js` | Benchmark of FC's buying in fast-forward (`docs/BENCHMARK.md`) |
| `tools/get-game.mjs` | Downloads the game the tests run against into `.game/` |
| `tests/`, `package.json`, `playwright.config.mjs`, `.github/workflows/tests.yml` | The tests |
| `.github/workflows/release.yml` | Publishes the GitHub Release with the zip |
| `docs/UPSTREAM_README.md` | erbkaiser's README: what every upstream FC option does |
| `docs/GAME_NOTES.md` | Game and FC mechanics verified in the code |
| `docs/BENCHMARK.md` | How the benchmark works, results so far, what it should answer next |
| `docs/HUB_BRIEF.md` | What to say about FC+ on the hub (legilly.com) |
| `TODO.md` | Where work stands and the next steps |

## Rules for the code

- **Upstream files (`src/fc_*.js`, `cc_upgrade_prerequisites.js`) stay unmodified.** Globals wrapped so far:
  `FCStart`, `fcClickCookie`, `recommendedSettingsAction`, `drawCircles`, `autoCookie`, `safeBuy`, `purchaseEfficiency`, `baseClickingCps`, building `tooltip`, `Game.crateTooltip`, `Game.Ascend`, `Game.Reincarnate`.
  Wrappers must exist before `registerMod` runs, which the load order in `frozen_cookies.js` guarantees.
  A wrapper installed again from a task (it checks
  whether it is already there) goes through `FCP.wrapOnce(obj, name, tag, make)`: it carries over the
  markers of other FC+ wrappers on the same function, so two modules can wrap it in either order.
- New options go in `FCP.preferenceValues` (fcp_core.js): they show up in the menu, save and load by
  themselves. Use multiple-choice values, not free numbers. Give each a `recommended:` value next to its
  `default:`: **Apply recommended options** sets every option that has one (no separate list to keep up).
- Periodic work: `FCP.addTask(name, enabledTest, fn, intervalMs)`. Restarted whenever FC restarts; an
  exception is logged once instead of killing the interval.
- Spend cookies only through `FCP.canSpend(cost)` / `FCP.spare()`, so nothing eats FC's golden cookie bank.
  Read the bank itself with `FCP.bankTarget()`, never `delayAmount()` directly.
- A call into FC or the game that may fail (caches not built at boot, a minigame not loaded) goes through
  `FCP.attempt(name, fn, fallback)`, not an empty `catch`: the first failure of each name is reported in
  the console, and the tests count those reports as errors.
- Values kept across reloads: `FCP.store(key, value)` (JSON in localStorage), or `FCP.runStore(key, fresh)`
  for one that only lasts the current run.
- Shared helpers to use instead of rewriting them: `FCP.shortTime` (every time shown), `FCP.escape`,
  `FCP.realClickRate` / `FCP.autoclicking` / `FCP.cookieRate` (fcp_clicks.js), `FCP.medianSpawnFrame`
  (golden cookie and reindeer timing), the Christmas numbers (`FCP.REINDEER_GOAL`, `FCP.santaMax`,
  `FCP.reindeerWanted`, `FCP.reindeerSeconds` in fcp_season.js), `FCP.appendGroups` (menu lists).
- What a module is doing goes in `FCP.status["Name"]`; the infobox and the menu tracker show it.
- Per-run data in `localStorage` is keyed by `Game.startDate` (a new run starts fresh): `fcpAscendHold`,
  `fcpStockPaid`, `fcpStockVolume`. Others: `fcpChallengeRun`, `fcpGift`.
- **Two bots, one game:** FC already pops wrinklers, buys pledges, switches seasons, casts spells, buys dragon
  levels… Examples of wrapping it so they don't fight: `shouldPopWrinklers` leaves the poked wrinkler,
  FC's aura actions are blocked under smart auras, FC's auto-ascend is set aside under smart ascension.
- **FC's ratings miss things it doesn't model.** It scores Elder Pact as "no gain" (so never buys it),
  pledges whenever golden cookies beat wrath cookies (no wrinkler income in its model), and ignores
  achievements and completion. FC+ steps in where a goal needs it; leave income decisions to FC unless a
  benchmark says otherwise.
- **The game resets a lot at ascension** (see GAME_NOTES.md): any per-run goal needs a hold or must finish
  before ascending, and any state FC+ keeps must be per run.
- **At boot, minigames load after the save.** Anything that reads a minigame must cope with it missing
  (`minigameLoaded`), and nothing irreversible should happen in the first seconds.
- Infobox lines: short, with `FCP.shortTime(sec)` for durations (two biggest units: "5h 33m").
  Details belong in the README, the option hint or the FC menu tracker.
- A UI the game opens by itself (dragon menu, permanent slot prompt) must be closed again or never opened:
  the owner noticed every time.

## Releasing

- Version: `version` in `frozen_cookies.js` (shown in the FC menu as `v plus.X.Y.Z` and written to info.txt).
  A test checks it matches the newest `CHANGELOG.md` entry.
- Release zip: `FrozenCookiesPlus-X.Y.Z.zip`. Releases can also be started by hand (Actions → Release →
  Run workflow).
- The owner installs by unzipping the release into
  `...\steamapps\common\Cookie Clicker\resources\app\mods\local\` (replacing the old folder).
- `steamGameVersion` (written to info.txt) follows the Steam build of the game; `lastCompatibleVersion` is
  the newest version tested (a console warning appears above it).

## Testing

`npm test` first builds the mod and downloads the game (the official web version
mirrored at github.com/ozh/cookieclicker, commit `b843fa7` = web 2.052, the same content as Steam 2.053),
then loads the built bundle into it with Electron-like `module`/`exports` globals, as on Steam.

- `smoke.spec.mjs`: libraries, one-click achievements, sugar lumps, stocks (fees, brokers, near-ascension selling, per-run records), the Pantheon and garden after an ascension's reset, the Recommended button (Christmas resting season), the menu tracker and saving.
- `scoring.spec.mjs`: first-run scoring and research chain scoring.
- `hunter.spec.mjs`: unripe lump, wrinkler poking (and FC leaving the poked one alone), Elder Pact then 10 pledges via the Covenant cycle, the Covenant kept on after the pops (FC doesn't revoke it), the loan before ascending, the Neverclick and Speed baking Born Again runs, and leaving a player's own Born Again run alone.
- `lumps.spec.mjs`: the lump plan early in a run (buildings not bought yet) and the target order.
- `dragon.spec.mjs`: dragon training timing, the best known aura, the second slot at the top level, no switching back and forth, off leaves auras alone.
- `ascend.spec.mjs`: the heavenly upgrade list and buyer, the first and doubling ascensions, manual ascensions left alone, FC's doubling mode without a chips amount, goal holds (held while they advance, dropped after 2 h without progress, research only with Persistent memory, a new garden seed), the boot guard, permanent upgrade slots.
- `upgrades.spec.mjs`: every missing upgrade gets a source and the totals match the game's stats; the menu list and the infobox line.
- `bankrules.spec.mjs`: the Golden switch and Godzamok worth checks, extra upgrades waiting for the bank, reward cookies.
- `bankwatch.spec.mjs`: each reason the bank is below full.
- `shadow.spec.mjs`: every UI trick, shadow achievement, the gift, the marathon and the cheats, and that each puts the game back as it was.
- `garden.spec.mjs`: forces thousands of garden ticks; all seeds must unlock, then the sacrifice.
- `bulk.spec.mjs`: smart bulk counts (full 100 early, never below the bank, stops at worse value) and FC's autobuy at x100.
- `clicks.spec.mjs`: the click rate measurement and where it is used.
- `insight.spec.mjs`: store colours and badges, tooltips, the income breakdown, and switching it off.
- `infobox.spec.mjs`: the panel's wording, that clicks pass through it, and that it hides when turned off.
- `version.spec.mjs`: version, changelog and info.txt agree.

Run locally: `rm -rf Steam dist; CI=1 CHROME_PATH=/usr/bin/google-chrome npm test -- --workers=2` (about 4 minutes,
100 tests at 1.14.0). One file: `npx playwright test tests/ascend.spec.mjs`. `tests/game.mjs` has the helpers
(`loadGame`, `richGame`, `setOptions`, `won`, `noErrors`); `loadGame` skips the boot settling delay, and counts
FC+ console warnings and errors (`[FC+] ...`) with the page errors, so `noErrors` fails on them too. Tests that
wait on FC's intervals can be slow when the whole suite runs at once: give them generous poll timeouts.
For a one-off check of the game's data, a throwaway `tests/zz_*.spec.mjs` that logs with `console.log` works well
(delete it afterwards).

## Benchmark

Any change to how FC chooses purchases is measured before it ships: see [`docs/BENCHMARK.md`](docs/BENCHMARK.md).

## Updating

- **Upstream FC:** copy the new `fc_*.js` and `cc_upgrade_prerequisites.js` from erbkaiser/FrozenCookies
  into `src/`; add any new upstream file to `fcScriptList` (before the `fcp_*` files); check the wrapped
  functions still exist; run the tests.
- **New game version:** diff the game's `M.getMuts` (minigameGarden.js) against `FCP.gardenRecipes` (a
  seed without a recipe is skipped), look for new special achievements for `FCP.classifyAchievement` and
  the hunter, check `M.getRestingVal`, `M.buyGood`, `M.sellGood`; point `GAME_COMMIT` in `tools/get-game.mjs`
  at the new version and run the tests.
