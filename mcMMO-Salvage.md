# Salvage

Salvage breaks a tool or piece of armour back into the materials it was made from. It uses a **gold block** as its anvil: right-click the block while holding the item, and it is destroyed and its scrap drops out. It asks you to confirm before it consumes an enchanted item.

## How you level it

Salvage has no entry in the server's XP table, so salvaging does not raise the skill. The way up is credits: one credit is one level, spent with `/mcmmoredeem` (see [mcMMO](mcMMO.md#credits)).

## Levels and XP

Levels run **1 to 1000** in Retro mode, and the XP curve is the same for every skill - it is on the [mcMMO page](mcMMO.md#the-level-curve).

## Breakpoints

| Unlocks | Level |
|---|---|
| Scrap Collector rank 1 | 1 |
| Scrap Collector rank 2 | 100 |
| Arcane Salvage rank 1 | 100 |
| Scrap Collector rank 3 | 150 |
| Scrap Collector rank 4 | 200 |
| Scrap Collector rank 5 | 250 |
| Arcane Salvage rank 2 | 250 |
| Scrap Collector rank 6 | 300 |
| Scrap Collector rank 7 | 350 |
| Arcane Salvage rank 3 | 350 |
| Scrap Collector rank 8 | 400 |
| Arcane Salvage rank 4 | 500 |
| Arcane Salvage rank 5 | 650 |
| Arcane Salvage rank 6 | 750 |
| Arcane Salvage rank 7 | 850 |
| Arcane Salvage rank 8 | 1000 |

## Scrap Collector

Rank 1 unlocks at level **1** and is needed before you can salvage anything at all. Each rank raises the most materials one salvage can return:

| Rank | Level | Most scrap |
|---|---|---|
| 1 | 1 | 1 |
| 2 | 100 | 4 |
| 3 | 150 | 6 |
| 4 | 200 | 8 |
| 5 | 250 | 10 |
| 6 | 300 | 12 |
| 7 | 350 | 14 |
| 8 | 400 | 16 |

A damaged item returns less than the cap, and an item too worn to yield even one material is refused. Each item also has its own minimum Salvage level before it can be broken down.

## Arcane Salvage

Unlocks at **100** in eight ranks. On an enchanted item each enchantment rolls first for a full-level extraction, then for a partial one:

| Rank | Level | Full | Partial |
|---|---|---|---|
| 1 | 100 | 2.5% | 2.0% |
| 2 | 250 | 5.0% | 2.5% |
| 3 | 350 | 7.5% | 5.0% |
| 4 | 500 | 10.0% | 7.5% |
| 5 | 650 | 12.5% | 10.0% |
| 6 | 750 | 17.5% | 12.5% |
| 7 | 850 | 25.0% | 15.0% |
| 8 | 1000 | 32.5% | 17.5% |

A full extraction keeps the enchantment at its level, a partial one drops it by a level, and an enchantment that fails both is lost. Extracted enchantments arrive as an enchanted book. Enchantments above level 5 are treated as level 5.

## Commands

| Command | What it does |
|---|---|
| `/salvage` | Your Salvage level, XP and unlocks |
| `/mcstats` | Your levels, XP and power level |
| `/mcrank salvage` | Your Salvage leaderboard position |
| `/mctop salvage` | Top Salvage players |

See [mcMMO](mcMMO.md) for parties, credits and the other skills.
