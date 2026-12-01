# Mining

Mining levels from breaking stone, deepslate, ores and other mining blocks. It gives bonus drops and two abilities for clearing ore fast.

## How you level it

Every mining block you break gives Mining XP. Ores are worth far more than plain stone, and deepslate variants count as their own blocks.

## Levels and XP

Levels run **1 to 1000** in Retro mode, and the XP curve is the same for every skill - it is on the [mcMMO page](mcMMO.md#the-level-curve). Reaching 1000 takes about 11,000,000 XP, and the last level alone costs 21,000.

## Breakpoints

| Unlocks | Level |
|---|---|
| Double drops | 1 |
| Super Breaker | 50 |
| Bigger Bombs | 100 |
| Demolitions Expert | 100 |
| Blast Mining rank 1 | 100 |
| Blast Mining rank 2 | 250 |
| Blast Mining rank 3 | 350 |
| Blast Mining rank 4 | 500 |
| Blast Mining rank 5 | 650 |
| Blast Mining rank 6 | 750 |
| Blast Mining rank 7 | 850 |
| Blast Mining rank 8 | 1000 |
| Mother Lode | 1000 |

## Double drops

The chance of a bonus drop is linear in your level:

`chance = level × 0.1%`

so 10% at level 100, 50% at 500 and **100% at 1000**. Double drops also work when you mine with Silk Touch.

## Super Breaker

Right-click while holding a pickaxe to ready it, then mine to trigger it.

| | |
|---|---|
| Length | 20 seconds (its cap, reached at level 900) |
| Cooldown | 240 seconds |
| Effect | Digs faster, and a successful double-drop roll becomes a triple drop |
| Cost | Extra tool durability per block broken |

## Blast Mining

Unlocks at level 100 and ranks up every 100-150 levels. Right-click TNT to detonate it instantly.

| Rank | Level | Ore bonus | Blast radius | TNT damage taken |
|---|---|---|---|---|
| 1 | 100 | +35% | +1 | full |
| 2 | 250 | +40% | +1 | full |
| 3 | 350 | +45% | +2 | full |
| 4 | 500 | +50% | +2 | 25% less |
| 5 | 650 | +55% | +3 | 25% less |
| 6 | 750 | +60% | +3 | 50% less |
| 7 | 850 | +65% | +4 | 50% less |
| 8 | 1000 | +70% | +4 | immune |

Bigger Bombs and Demolitions Expert unlock at 100 and add blast radius and damage resistance on top. TNT can be detonated from up to **100 blocks** away.

## Mother Lode

Unlocks at **1000**, the maximum level. It is an extra-drops roll on top of double drops: 50% at level 10,000, which the 1000 cap brings down to **5% at 1000**.

## Commands

| Command | What it does |
|---|---|
| `/mining` | Your Mining level, XP and unlocks |
| `/mcrank mining` | Your Mining leaderboard position |
| `/mctop mining` | Top Mining players |
| `/mcability` | Toggle abilities arming on right-click |
| `/mccooldown` | Cooldowns on all your abilities |

See [mcMMO](mcMMO.md) for parties, credits and the other skills.
