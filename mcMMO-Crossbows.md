# Crossbows

Crossbows is new in mcMMO 2.3 and still being expanded. It levels from hitting things with a crossbow, and gives damage per rank through Powered Shot, ricochets through Trick Shot, and Limit Break damage against armoured players.

## How you level it

Every bolt that damages a mob or player gives Crossbows XP. Bolts do not have a draw bonus - they are always fully loaded - but longer shots are worth more than close ones.

## Levels and XP

Levels run **1 to 1000** in Retro mode, and the XP curve is the same for every skill - it is on the [mcMMO page](mcMMO.md#the-level-curve).

## Breakpoints

| Unlocks | Level |
|---|---|
| Powered Shot rank 1 | 1 |
| Trick Shot rank 1 | 50 |
| Limit Break rank 1 | 100 |
| Trick Shot rank 2, Limit Break rank 2 | 200 |
| Limit Break rank 3 | 300 |
| Trick Shot rank 3, Limit Break rank 4 | 400 |
| Limit Break rank 5 | 500 |
| Limit Break rank 6 | 600 |
| Limit Break rank 7 | 700 |
| Limit Break rank 8 | 800 |
| Limit Break rank 9 | 900 |
| Limit Break rank 10 | 1000 |

Powered Shot has 20 ranks: the first at level 1, the second at 100, then every 50 levels to 1000.

## Powered Shot

Each rank adds 10% of the bolt's own damage. The added damage is capped at **9 damage (4.5 hearts)** whatever your rank.

| Rank | Level | Bonus damage |
|---|---|---|
| 1 | 1 | +10% |
| 2 | 100 | +20% |
| 3 | 150 | +30% |
| 4 | 200 | +40% |
| 5 | 250 | +50% |
| 6 | 300 | +60% |
| 7 | 350 | +70% |
| 8 | 400 | +80% |
| 9 | 450 | +90% |
| 10 | 500 | +100% |
| 11 | 550 | +110% |
| 12 | 600 | +120% |
| 13 | 650 | +130% |
| 14 | 700 | +140% |
| 15 | 750 | +150% |
| 16 | 800 | +160% |
| 17 | 850 | +170% |
| 18 | 900 | +180% |
| 19 | 950 | +190% |
| 20 | 1000 | +200% |

## Trick Shot

Bolts ricochet off solid blocks instead of stopping. Each rank buys one more bounce per bolt, so rank 3 can bounce three times before it stops.

| Rank | Level | Max ricochets |
|---|---|---|
| 1 | 50 | 1 |
| 2 | 200 | 2 |
| 3 | 400 | 3 |

A bolt that hits a block square on does not bounce on that first impact - only glancing hits do. The bounced bolt keeps the damage, crit and enchantments of the original.

## Limit Break

Ten ranks, one every 100 levels from 100 to 1000. Limit Break raises the damage ceiling on your hits, so a high-rank strike is not clipped before it lands. On this server it is **PvP only** - `AllowPVE` is false in the config, so it does nothing to mobs. The per-rank figures live in the plugin code rather than the server configs, so this page does not quote them.

## Commands

| Command | What it does |
|---|---|
| `/crossbows` | Your Crossbows level, XP and unlocks |
| `/mcstats` | Your levels, XP and power level |
| `/mcrank crossbows` | Your Crossbows leaderboard position |
| `/mctop crossbows` | Top Crossbows players |

See [mcMMO](mcMMO.md) for parties, credits and the other skills.
