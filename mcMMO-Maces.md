# Maces

Maces levels from fighting with a mace. It is new in mcMMO 2.3. It adds flat damage with Crush and a chance to cripple what you hit. It has no active ability.

## How you level it

Hit mobs or players with a mace to earn Maces XP. Maces is enabled for both PvE and PvP.

## Levels and XP

Levels run **1 to 1000** in Retro mode, and the XP curve is the same for every skill - it is on the [mcMMO page](mcMMO.md#the-level-curve).

## Breakpoints

| Unlocks | Level |
|---|---|
| Cripple rank 1 | 50 |
| Crush rank 1 | 100 |
| Limit Break ranks 1-10 | 100, 200, 300 ... 1000 |
| Cripple rank 2 | 200 |
| Crush rank 2 | 250 |
| Cripple rank 3 | 400 |
| Crush rank 3 | 750 |
| Cripple rank 4 | 800 |
| Crush rank 4 | 900 |

## Crush

Adds flat damage to mace hits. Rank 1 adds 0.5 damage, and each rank after that adds another 1.0.

| Rank | Level | Bonus damage |
|---|---|---|
| 1 | 100 | +0.5 |
| 2 | 250 | +1.5 |
| 3 | 750 | +2.5 |
| 4 | 900 | +3.5 |

## Cripple

A chance on each hit to cripple the target.

| Rank | Level | Chance per hit |
|---|---|---|
| 1 | 50 | 10% |
| 2 | 200 | 15% |
| 3 | 400 | 20% |
| 4 | 800 | 33% |


## Limit Break

Ten ranks, one every 100 levels from 100 to 1000. Limit Break raises the damage ceiling on your hits, so a high-rank strike is not clipped before it lands. On this server it is **PvP only** - `AllowPVE` is false in the config, so it does nothing to mobs.

## Commands

| Command | What it does |
|---|---|
| `/maces` | Your Maces level, XP and unlocks |
| `/mcstats` | Your levels, XP and power level |
| `/mcrank maces` | Your Maces leaderboard position |
| `/mctop maces` | Top Maces players |

See [mcMMO](mcMMO.md) for parties, credits and the other skills.
