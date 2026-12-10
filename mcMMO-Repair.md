# Repair

Repair is the mcMMO anvil skill. You place an **iron block** - the mcMMO anvil, not the vanilla one - and right-click it while holding a tool or piece of armour. It spends one iron block to restore durability, and it asks you to confirm before it consumes an enchanted item.

## How you level it

Every repair pays XP for the share of durability you put back, multiplied by the material. The base is **1,000 XP**, so a full repair pays 2,500 for iron, 5,000 for diamond and 6,000 for netherite. An item at full durability is refused and pays nothing.

| Material | Multiplier |
|---|---|
| Gold | 0.3 |
| Wood | 0.6 |
| Stone | 1.3 |
| Other | 1.5 |
| Leather | 1.6 |
| String | 1.8 |
| Copper | 2.0 |
| Iron | 2.5 |
| Diamond | 5.0 |
| Netherite | 6.0 |

## Levels and XP

This skill has no configured level cap in Retro mode, and the XP curve is the same for every skill - it is on the [mcMMO page](mcMMO.md#the-level-curve).

## Breakpoints

| Unlocks | Level |
|---|---|
| Repair Mastery | 1 |
| Arcane Forging rank 1 | 100 |
| Arcane Forging rank 2 | 250 |
| Arcane Forging rank 3 | 350 |
| Super Repair | 400 |
| Arcane Forging rank 4 | 500 |
| Arcane Forging rank 5 | 650 |
| Arcane Forging rank 6 | 750 |
| Arcane Forging rank 7 | 850 |
| Arcane Forging rank 8 | 1000 |

## Repair Mastery

One iron block restores more durability as you level. The bonus is linear and caps at **+200% at 1000**:

`bonus = level × 0.2%`

| Level | Extra durability |
|---|---|
| 250 | +50% |
| 500 | +100% |
| 750 | +150% |
| 1000 | +200% |

## Super Repair

Unlocks at **400**. Each repair has a chance to restore twice as much, at **0.1% per level**:

| Level | Chance |
|---|---|
| 400 | 40% |
| 500 | 50% |
| 750 | 75% |
| 1000 | 100% |

It rolls on top of Repair Mastery, so a Super Repair at 1000 restores six times the base amount.

## Arcane Forging

Unlocks at **100** in eight ranks. Each enchantment on the item is rolled separately when you repair it: first to survive, then to stay at its level.

| Rank | Level | Enchant kept | Downgraded |
|---|---|---|---|
| 1 | 100 | 10% | 75% |
| 2 | 250 | 20% | 50% |
| 3 | 350 | 30% | 40% |
| 4 | 500 | 40% | 30% |
| 5 | 650 | 50% | 25% |
| 6 | 750 | 50% | 20% |
| 7 | 850 | 60% | 15% |
| 8 | 1000 | 60% | 10% |

The kept column is the chance an enchantment survives. The downgraded column is the chance a surviving enchantment then drops one level; it never goes below I. Below rank 1 every enchantment is lost. Enchantments above level 5 are treated as level 5.

## Commands

| Command | What it does |
|---|---|
| `/repair` | Your Repair level, XP and unlocks |
| `/mcstats` | Your levels, XP and power level |
| `/mcrank repair` | Your Repair leaderboard position |
| `/mctop repair` | Top Repair players |

See [mcMMO](mcMMO.md) for parties, credits and the other skills.
