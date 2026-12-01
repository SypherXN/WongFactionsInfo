# Spears

Spears levels from fighting with a spear. It is new in mcMMO 2.3. It adds flat damage with Spear Mastery and a chance-based Momentum effect. It has no active ability.

## How you level it

Hit mobs or players with a spear to earn Spears XP. Spears is enabled for both PvE and PvP.

## Levels and XP

Levels run **1 to 1000** in Retro mode, and the XP curve is the same for every skill - it is on the [mcMMO page](mcMMO.md#the-level-curve).

## Breakpoints

| Unlocks | Level |
|---|---|
| Momentum rank 1 | 1 |
| Spear Mastery rank 1 | 50 |
| Limit Break ranks 1-10 | 100, 200, 300 ... 1000 |
| Momentum rank 2 | 100 |
| Spear Mastery rank 2 | 150 |
| Momentum rank 3 | 150 |
| Momentum rank 4 | 200 |
| Momentum rank 5 | 250 |
| Spear Mastery rank 3 | 300 |
| Momentum rank 6 | 400 |
| Spear Mastery rank 4 | 450 |
| Momentum rank 7 | 500 |
| Momentum rank 8 | 600 |
| Spear Mastery rank 5 | 600 |
| Spear Mastery rank 6 | 750 |
| Momentum rank 9 | 800 |
| Spear Mastery rank 7 | 900 |
| Momentum rank 10 | 950 |
| Spear Mastery rank 8 | 1000 |

## Spear Mastery

Adds flat damage to every spear hit: **0.4 per rank**.

| Rank | Level | Bonus damage |
|---|---|---|
| 1 | 50 | +0.4 |
| 2 | 150 | +0.8 |
| 3 | 300 | +1.2 |
| 4 | 450 | +1.6 |
| 5 | 600 | +2.0 |
| 6 | 750 | +2.4 |
| 7 | 900 | +2.8 |
| 8 | 1000 | +3.2 |

## Momentum

A chance on each hit to trigger Momentum. It has ten ranks, and the chance goes up 5 points per rank.

| Rank | Level | Chance per hit |
|---|---|---|
| 1 | 1 | 5% |
| 2 | 100 | 10% |
| 3 | 150 | 15% |
| 4 | 200 | 20% |
| 5 | 250 | 25% |
| 6 | 400 | 30% |
| 7 | 500 | 35% |
| 8 | 600 | 40% |
| 9 | 800 | 45% |
| 10 | 950 | 50% |

The server configs do not describe what Momentum does when it triggers.

## Limit Break

Ten ranks, one every 100 levels from 100 to 1000. Limit Break raises the damage ceiling on your hits, so a high-rank strike is not clipped before it lands. On this server it is **PvP only** - `AllowPVE` is false in the config, so it does nothing to mobs. The per-rank figures live in the plugin code rather than the server configs, so this page does not quote them.

## Commands

| Command | What it does |
|---|---|
| `/spears` | Your Spears level, XP and unlocks |
| `/mcstats` | Your levels, XP and power level |
| `/mcrank spears` | Your Spears leaderboard position |
| `/mctop spears` | Top Spears players |

See [mcMMO](mcMMO.md) for parties, credits and the other skills.
