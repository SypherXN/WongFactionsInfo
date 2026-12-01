# Alchemy

Alchemy levels from brewing. It brews faster and, at higher ranks, lets you drop ingredients into the stand that vanilla does not accept, which opens potions such as Haste, Absorption and Resistance.

## How you level it

Each potion brewed pays XP by how far along the recipe it is:

| Potion | XP |
|---|---|
| Base potion | 666 |
| With one ingredient | 1,111 |
| With one ingredient and one amplifier | 1,750 |
| With one ingredient and two amplifiers | 2,250 |
| With the amplifiers swapped | 0 |

## Levels and XP

Levels run **1 to 1000** in Retro mode, and the XP curve is the same for every skill - it is on the [mcMMO page](mcMMO.md#the-level-curve).

## Breakpoints

| Unlocks | Level |
|---|---|
| Catalysis | 1 |
| Concoctions rank 1 | 1 |
| Concoctions rank 2 | 100 |
| Concoctions rank 3 | 200 |
| Concoctions rank 4 | 350 |
| Concoctions rank 5 | 500 |
| Concoctions rank 6 | 750 |
| Concoctions rank 7 | 900 |
| Concoctions rank 8 | 1000 |

## Catalysis

Unlocks at **1**. Brewing speed rises in a straight line from 1× to **4× at 1000**:

`speed = 1 + 3 × level / 1000`

| Level | Speed |
|---|---|
| 250 | 1.75× |
| 500 | 2.5× |
| 750 | 3.25× |
| 1000 | 4× |

A vanilla brew takes 400 ticks, or 20 seconds. At 4× it takes 100 ticks, or 5 seconds.

## Concoctions

Rank 1 is there from the start and covers the ordinary ingredients. Each rank after it adds more:

| Rank | Level | Adds |
|---|---|---|
| 1 | 1 | the vanilla ingredients |
| 2 | 100 | carrot, slime ball, phantom membrane |
| 3 | 200 | quartz |
| 4 | 350 | apple, rotten flesh |
| 5 | 500 | brown mushroom, ink sac |
| 6 | 750 | fern |
| 7 | 900 | poisonous potato |
| 8 | 1000 | golden apple |

Those extra ingredients brew the potions vanilla has no recipe for: Haste, Dullness, Slow Falling, Absorption, Health Boost, Hunger, Nausea, Blindness, Saturation, Decay and Resistance. An ingredient above your rank cannot be brewed - the stand will not start.

## Commands

| Command | What it does |
|---|---|
| `/alchemy` | Your Alchemy level, XP and unlocks |
| `/mcstats` | Your levels, XP and power level |
| `/mcrank alchemy` | Your Alchemy leaderboard position |
| `/mctop alchemy` | Top Alchemy players |

See [mcMMO](mcMMO.md) for parties, credits and the other skills.
