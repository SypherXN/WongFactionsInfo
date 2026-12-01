# Herbalism

Herbalism levels from harvesting crops and other plants. It gives bonus crops, Green Terra, auto-replanting and better food.

## How you level it

Every crop or plant you harvest gives Herbalism XP. Different plants are worth different amounts.

## Levels and XP

Levels run **1 to 1000** in Retro mode, and the XP curve is the same for every skill - it is on the [mcMMO page](mcMMO.md#the-level-curve).

## Breakpoints

| Unlocks | Level |
|---|---|
| Double drops | 1 |
| Green Terra | 50 |
| Farmer's Diet rank 1 | 200 |
| Green Thumb rank 1 | 250 |
| Farmer's Diet rank 2 | 400 |
| Green Thumb rank 2 | 500 |
| Farmer's Diet rank 3 | 600 |
| Green Thumb rank 3 | 750 |
| Farmer's Diet rank 4 | 800 |
| Farmer's Diet rank 5 | 1000 |
| Green Thumb rank 4 | 1000 |
| Verdant Bounty | 1000 |

## Double drops

The chance of a bonus crop is linear in your level:

`chance = level × 0.1%`

so 10% at level 100, 50% at 500 and **100% at 1000**, where it maxes.

## Verdant Bounty

Unlocks at **1000**, the maximum level. The config sets 50% at level 10,000, which you cannot reach, so the real chance at 1000 is **5%**.

## Green Terra

Right-click while holding a hoe to ready it, then harvest to trigger it.

| | |
|---|---|
| Unlocks | Level 50 |
| Length | 15 seconds (its cap, reached at level 650) |
| Cooldown | 240 seconds |
| Effect | Green Thumb fires every time instead of rolling, and bonus drops become triple |
| Cost | Extra tool durability per block broken |

## Green Thumb

Replants crops for you. It has four ranks, at 250, 500, 750 and 1000. The replant chance is linear in your level:

`chance = level × 0.1%`

so 100% at 1000. While Green Terra is active it always fires, whatever the roll.

## Farmer's Diet

Five ranks, at 200, 400, 600, 800 and 1000. It improves how much hunger crops and other food restore.

## Other chances in the config

These appear in the server config, but no unlock level is set for them in the rank file.

| Chance | At level 1000 | Formula |
|---|---|---|
| Hylian Luck | 10% | `level × 0.01%` |
| Shroom Thumb | 50% | `level × 0.05%` |

## Commands

| Command | What it does |
|---|---|
| `/herbalism` | Your Herbalism level, XP and unlocks |
| `/mcstats` | Your levels, XP and power level |
| `/mcrank herbalism` | Your Herbalism leaderboard position |
| `/mctop herbalism` | Top Herbalism players |

See [mcMMO](mcMMO.md) for parties, credits and the other skills.
