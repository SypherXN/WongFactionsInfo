# Smelting

Smelting levels from the furnace. Every item you smelt pays XP, and the levels make your fuel burn longer, sometimes double the result and multiply the vanilla XP you get for smelting.

## How you level it

Each item you take out of a furnace pays XP by what it is. Plain ores are worth least and the deepslate versions pay more:

| Smelted | XP |
|---|---|
| Cobbled deepslate | 5 |
| Coal ore | 10 |
| Copper ore, raw copper, copper nugget, redstone ore | 15 |
| Deepslate coal ore | 20 |
| Iron ore, raw iron, nether quartz ore | 25 |
| Deepslate copper ore | 25 |
| Deepslate redstone ore | 30 |
| Gold ore, nether gold ore | 35 |
| Deepslate iron ore, lapis ore | 40 |
| Deepslate gold ore | 50 |
| Deepslate lapis ore | 60 |
| Diamond ore | 75 |
| Emerald ore | 100 |
| Deepslate emerald ore | 110 |
| Deepslate diamond ore | 140 |
| Ancient debris | 200 |

## Levels and XP

Levels run **1 to 1000** in Retro mode, and the XP curve is the same for every skill - it is on the [mcMMO page](mcMMO.md#the-level-curve).

## Breakpoints

| Unlocks | Level |
|---|---|
| Second Smelt | 1 |
| Fuel Efficiency rank 1 | 100 |
| Understanding the Art rank 1 | 100 |
| Understanding the Art rank 2 | 250 |
| Understanding the Art rank 3 | 350 |
| Fuel Efficiency rank 2 | 500 |
| Understanding the Art rank 4 | 500 |
| Understanding the Art rank 5 | 650 |
| Fuel Efficiency rank 3 | 750 |
| Understanding the Art rank 6 | 750 |
| Understanding the Art rank 7 | 850 |
| Understanding the Art rank 8 | 1000 |
| Flux Mining | no unlock level |

## Second Smelt

The chance to double a smelt is linear and caps at **50% at 1000**:

`chance = level × 0.05%`

| Level | Chance |
|---|---|
| 250 | 12.5% |
| 500 | 25% |
| 750 | 37.5% |
| 1000 | 50% |

A second smelt adds one more of the result. It is skipped when the result slot is close to a full stack.

## Fuel Efficiency

Three ranks, each multiplying how long a piece of fuel burns:

| Rank | Level | Burn time |
|---|---|---|
| 1 | 100 | ×2 |
| 2 | 500 | ×3 |
| 3 | 750 | ×4 |

It lengthens the burn, not the smelting speed.

## Understanding the Art

Eight ranks, each raising the vanilla XP a furnace gives you:

| Rank | Level | Vanilla XP |
|---|---|---|
| 1 | 100 | ×1 |
| 2 | 250 | ×2 |
| 3 | 350 | ×3 |
| 4 | 500 | ×3 |
| 5 | 650 | ×4 |
| 6 | 750 | ×4 |
| 7 | 850 | ×5 |
| 8 | 1000 | ×5 |

## Flux Mining

The advanced config still carries a Flux Mining block: a flat **33%** chance for ore to smelt the moment you mine it, with no scaling by level. Nothing in the skill ranks sets a level for it, so there is no rank to unlock here.

## Commands

| Command | What it does |
|---|---|
| `/smelting` | Your Smelting level, XP and unlocks |
| `/mcstats` | Your levels, XP and power level |
| `/mcrank smelting` | Your Smelting leaderboard position |
| `/mctop smelting` | Top Smelting players |

See [mcMMO](mcMMO.md) for parties, credits and the other skills.
