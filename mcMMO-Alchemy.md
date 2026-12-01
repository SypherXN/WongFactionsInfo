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
| 1 | 1 | the vanilla ingredients, plus breeze rod, stone, slime block and cobweb |
| 2 | 100 | carrot, slime ball, phantom membrane |
| 3 | 200 | quartz, rabbit's foot |
| 4 | 350 | apple, rotten flesh |
| 5 | 500 | brown mushroom, ink sac |
| 6 | 750 | fern |
| 7 | 900 | poisonous potato |
| 8 | 1000 | golden apple |

Those extra ingredients brew the potions vanilla has no recipe for: Haste, Dullness, Absorption, Health Boost, Hunger, Nausea, Blindness, Saturation, Decay and Resistance. An ingredient above your rank cannot be brewed - the stand will not start.

## What the extra ingredients brew

Each one goes into an **Awkward Potion**. Glowstone Dust makes the level II version and Redstone the extended one, as usual.

| Ingredient | Level | Makes | Normal | II | Extended |
|---|---|---|---|---|---|
| Carrot | 100 | Haste | 180 s | 90 s | 360 s |
| Slime Ball | 100 | Dullness (Mining Fatigue) | 180 s | 90 s | 360 s |
| Quartz | 200 | Absorption | 90 s | 45 s | 180 s |
| Apple | 350 | Health Boost | 90 s | 45 s | 180 s |
| Rotten Flesh | 350 | Hunger | 45 s | 22.5 s | 90 s |
| Brown Mushroom | 500 | Nausea | 22.5 s | 11.25 s | 45 s |
| Ink Sac | 500 | Blindness | 11.25 s | 5.6 s | 22.5 s |
| Fern | 750 | Saturation | 0.4 s | 0.2 s | 0.8 s |
| Poisonous Potato | 900 | Decay (Wither) | 22.5 s | 11.25 s | 45 s |
| Golden Apple | 1000 | Resistance | 22.5 s | 11.25 s | 45 s |

Saturation is not a typo: it is 8 ticks in the config, so the potion is a curiosity rather than a buff.

**Rabbit's Foot** and **Phantom Membrane** are gated the same way but brew the ordinary Leaping and Slow Falling, with vanilla durations.

Four more sit in rank 1 with no level II or extended version:

| Ingredient | Makes | Duration |
|---|---|---|
| Breeze Rod | Wind Charging | 180 s |
| Stone | Infestation | 180 s |
| Slime Block | Oozing | 180 s |
| Cobweb | Weaving | 180 s |

## Commands

| Command | What it does |
|---|---|
| `/alchemy` | Your Alchemy level, XP and unlocks |
| `/mcstats` | Your levels, XP and power level |
| `/mcrank alchemy` | Your Alchemy leaderboard position |
| `/mctop alchemy` | Top Alchemy players |

See [mcMMO](mcMMO.md) for parties, credits and the other skills.
