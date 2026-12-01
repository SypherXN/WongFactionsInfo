# Archery

Archery levels from hitting things with a bow. It adds damage to every arrow, gives you a chance to daze players, lets you pick arrows back up off the mobs you kill, and adds Limit Break damage against armoured players.

## How you level it

Every arrow that damages a mob or player gives Archery XP. A fully drawn bow is worth double (ForceMultiplier 2.0), and distant hits are worth more than point-blank ones.

## Levels and XP

Levels run **1 to 1000** in Retro mode, and the XP curve is the same for every skill - it is on the [mcMMO page](mcMMO.md#the-level-curve).

## Breakpoints

| Unlocks | Level |
|---|---|
| Skill Shot rank 1 | 1 |
| Arrow Retrieval | 1 |
| Daze | 1 |
| Limit Break rank 1 | 100 |
| Limit Break rank 2 | 200 |
| Limit Break rank 3 | 300 |
| Limit Break rank 4 | 400 |
| Limit Break rank 5 | 500 |
| Limit Break rank 6 | 600 |
| Limit Break rank 7 | 700 |
| Limit Break rank 8 | 800 |
| Limit Break rank 9 | 900 |
| Limit Break rank 10 | 1000 |

Skill Shot has 20 ranks. The first is there at level 1, the second at 100, and then they come every 50 levels to 1000 - the full table is below.

## Skill Shot

Each rank adds 10% of the arrow's own damage. The added damage is capped at **9 damage (4.5 hearts)** whatever your rank.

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

On a plain bow the 9 damage cap arrives around rank 10. The last ranks mostly matter for bows with Power.

## Daze

A dazed arrow spins the target's view and hits for an extra **4 damage (2 hearts)**. Daze only works on players, not mobs.

The chance is 0.05% per level:

| Level | Daze chance |
|---|---|
| 100 | 5% |
| 500 | 25% |
| 1000 | 50% |

It maxes at **50% on level 1000**, the cap.

## Arrow Retrieval

When an arrow kills a mob, you have a chance to get the arrows that hit it back, dropped where it died. Arrows from an Infinity bow cannot be retrieved.

The chance is 0.1% per level:

| Level | Retrieval chance |
|---|---|
| 100 | 10% |
| 500 | 50% |
| 1000 | 100% |

It maxes at **100% on level 1000**.

## Limit Break

Limit Break adds damage to arrows that hit players in heavy armour. The raw bonus is your rank, so rank 10 is 10 damage before the armour adjustment. It is then scaled by the target's armour quality: **×0.25** for leather-tier, going up to **×1.00** for diamond and netherite. It ranks up every 100 levels.

Limit Break is PvP only here - `AllowPVE` is false in the server config.

## Commands

| Command | What it does |
|---|---|
| `/archery` | Your Archery level, XP and unlocks |
| `/mcstats` | Your levels, XP and power level |
| `/mcrank archery` | Your Archery leaderboard position |
| `/mctop archery` | Top Archery players |

See [mcMMO](mcMMO.md) for parties, credits and the other skills.
