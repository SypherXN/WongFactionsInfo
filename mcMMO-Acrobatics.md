# Acrobatics

Acrobatics levels from falling and from getting hit. It gives you a chance to cancel fall damage with a roll, and a chance to halve any other damage with a dodge.

## How you level it

Landing a fall gives Acrobatics XP, and a successful roll or dodge gives more. A fall within 5 seconds of a teleport gives nothing, so you cannot farm it from a teleport pad.

## Levels and XP

Levels run **1 to 1000** in Retro mode, and the XP curve is the same for every skill - it is on the [mcMMO page](mcMMO.md#the-level-curve).

## Breakpoints

| Unlocks | Level |
|---|---|
| Roll | 1 |
| Graceful Roll | 1 |
| Dodge | 1 |

All three are there from level 1. They scale with level rather than unlocking in steps.

## Roll

Roll cancels a fall outright, up to a limit on how much damage it can absorb. The chance is 0.1% per level, so it maxes at **100% on level 1000**.

| Level | Roll chance | Max fall damage cancelled |
|---|---|---|
| 250 | 25% | 7 (3.5 hearts) |
| 500 | 50% | 7 (3.5 hearts) |
| 750 | 75% | 7 (3.5 hearts) |
| 1000 | 100% | 7 (3.5 hearts) |

## Graceful Roll

Sneak while falling to make it a graceful roll. It cancels up to **14 damage (7 hearts)** instead of 7, and the chance is doubled - which puts it at **100% by level 500**.

## Dodge

Dodge halves the damage of a hit that would otherwise land. The chance is 0.02% per level:

| Level | Dodge chance |
|---|---|
| 100 | 2% |
| 500 | 10% |
| 1000 | 20% |

It maxes at **20% on level 1000**. Dodge covers lightning as well: `Prevent_Dodge_Lightning` is false in the server config.

## Commands

| Command | What it does |
|---|---|
| `/acrobatics` | Your Acrobatics level, XP and unlocks |
| `/mcstats` | Your levels, XP and power level |
| `/mcrank acrobatics` | Your Acrobatics leaderboard position |
| `/mctop acrobatics` | Top Acrobatics players |

See [mcMMO](mcMMO.md) for parties, credits and the other skills.
