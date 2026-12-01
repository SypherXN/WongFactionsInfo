# Axes

Axes levels from fighting with an axe. It adds flat damage, critical hits, armour damage and knockback, plus an ability that hits everything around you.

## How you level it

Hit mobs or players with an axe to earn Axes XP. Axes is enabled for both PvE and PvP.

## Levels and XP

Levels run **1 to 1000** in Retro mode, and the XP curve is the same for every skill - it is on the [mcMMO page](mcMMO.md#the-level-curve).

## Breakpoints

| Unlocks | Level |
|---|---|
| Critical Strikes | 1 |
| Armor Impact rank 1 | 1 |
| Skull Splitter | 50 |
| Axe Mastery rank 1 | 50 |
| Limit Break ranks 1-10 | 100, 200, 300 ... 1000 |
| Axe Mastery ranks 2-4 | 100, 150, 200 |
| Armor Impact ranks 2-20 | 100, then every 50 levels to 1000 |
| Greater Impact | 250 |

## Axe Mastery

Adds flat damage to every axe hit: **1.0 per rank**.

| Rank | Level | Bonus damage |
|---|---|---|
| 1 | 50 | +1 |
| 2 | 100 | +2 |
| 3 | 150 | +3 |
| 4 | 200 | +4 |

It is maxed at level 200.

## Critical Strikes

A chance on each hit to multiply the damage.

`chance = 37.5% × min(level, 1000) / 1000`

| Level | Chance |
|---|---|
| 100 | 3.75% |
| 500 | 18.75% |
| 1000 | **37.5%** |

The maximum is reached at 1000, the level cap.

| Target | Damage multiplier |
|---|---|
| Mobs | x2.0 |
| Players | x1.5 |

## Armor Impact

Each hit has a **25%** chance to damage the durability of the target's armour. The damage is 6.5 per rank, and there are 20 ranks.

| Rank | Level | Durability damage |
|---|---|---|
| 1 | 1 | 6.5 |
| 2 | 100 | 13 |
| 5 | 250 | 32.5 |
| 10 | 500 | 65 |
| 15 | 750 | 97.5 |
| 20 | 1000 | 130 |

After rank 2, a new rank comes every 50 levels.

## Greater Impact

Unlocks at 250. Each hit has a **25%** chance to knock the target back with a 1.5 velocity modifier and add **+2 damage**. It is a flat chance and does not scale with level.

## Skull Splitter

Right-click while holding an axe to ready it, then hit something to trigger it.

| | |
|---|---|
| Unlocks | Level 50 |
| Length | 10 seconds (its cap, reached at level 400) |
| Cooldown | 240 seconds |
| Effect | Every mob in a 2.5-block cube around your target takes half the hit's damage |
| Targets | 1 with a wooden or gold axe, 2 stone, 3 iron, 4 diamond, 5 netherite |
| Cost | Extra axe durability per hit |

## Limit Break

Ten ranks, one every 100 levels from 100 to 1000. Limit Break raises the damage ceiling on your hits, so a high-rank strike is not clipped before it lands. On this server it is **PvP only** - `AllowPVE` is false in the config, so it does nothing to mobs. The per-rank figures live in the plugin code rather than the server configs, so this page does not quote them.

## Commands

| Command | What it does |
|---|---|
| `/axes` | Your Axes level, XP and unlocks |
| `/mcstats` | Your levels, XP and power level |
| `/mcrank axes` | Your Axes leaderboard position |
| `/mctop axes` | Top Axes players |

See [mcMMO](mcMMO.md) for parties, credits and the other skills.
