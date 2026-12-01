# Tridents

Tridents is new in mcMMO 2.3 and still being expanded. It levels from fighting with a trident, close up or thrown, and gives a flat damage bonus on every hit plus Limit Break damage against armoured players.

## How you level it

Every trident hit on a mob or player gives Tridents XP, whether you swing it or throw it. Players only count if PvP XP is on for the server.

## Levels and XP

Levels run **1 to 1000** in Retro mode, and the XP curve is the same for every skill - it is on the [mcMMO page](mcMMO.md#the-level-curve).

## Breakpoints

| Unlocks | Level |
|---|---|
| Impale rank 1 | 50 |
| Limit Break rank 1 | 100 |
| Impale rank 2 | 150 |
| Limit Break rank 2 | 200 |
| Impale rank 3 | 250 |
| Limit Break rank 3 | 300 |
| Impale rank 4 | 350 |
| Limit Break rank 4 | 400 |
| Impale rank 5 | 450 |
| Limit Break rank 5 | 500 |
| Impale rank 6 | 550 |
| Limit Break rank 6 | 600 |
| Impale rank 7 | 650 |
| Limit Break rank 7 | 700 |
| Impale rank 8 | 750 |
| Limit Break rank 8 | 800 |
| Impale rank 9 | 850 |
| Limit Break rank 9 | 900 |
| Impale rank 10 | 1000 |
| Limit Break rank 10 | 1000 |

## Impale

Impale adds flat damage to every trident hit. Rank 1 gives **+1.0 damage**, and each rank after adds **+0.5**, reaching **+5.5 at rank 10**.

| Rank | Level | Bonus damage |
|---|---|---|
| 1 | 50 | +1.0 |
| 2 | 150 | +1.5 |
| 3 | 250 | +2.0 |
| 4 | 350 | +2.5 |
| 5 | 450 | +3.0 |
| 6 | 550 | +3.5 |
| 7 | 650 | +4.0 |
| 8 | 750 | +4.5 |
| 9 | 850 | +5.0 |
| 10 | 1000 | +5.5 |

On a melee swing the bonus is scaled by your attack charge, so a spam-clicked hit gets a fraction of it. Thrown tridents get the full bonus with no charge scaling.

## Limit Break

Ten ranks, one every 100 levels from 100 to 1000. Limit Break raises the damage ceiling on your hits, so a high-rank strike is not clipped before it lands. On this server it is **PvP only** - `AllowPVE` is false in the config, so it does nothing to mobs. The per-rank figures live in the plugin code rather than the server configs, so this page does not quote them.

## Commands

| Command | What it does |
|---|---|
| `/tridents` | Your Tridents level, XP and unlocks |
| `/mcstats` | Your levels, XP and power level |
| `/mcrank tridents` | Your Tridents leaderboard position |
| `/mctop tridents` | Top Tridents players |

See [mcMMO](mcMMO.md) for parties, credits and the other skills.
