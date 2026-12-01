# Woodcutting

Woodcutting levels from chopping logs with an axe. It gives bonus log drops, Tree Feller to fell a whole tree, and a few tools for dealing with leaves.

## How you level it

Every log you chop gives Woodcutting XP. Tree Feller gives XP for each log it breaks.

## Levels and XP

Levels run **1 to 1000** in Retro mode, and the XP curve is the same for every skill - it is on the [mcMMO page](mcMMO.md#the-level-curve).

## Breakpoints

| Unlocks | Level |
|---|---|
| Harvest Lumber (double drops) | 1 |
| Tree Feller | 50 |
| Leaf Blower | 150 |
| Knock on Wood rank 1 | 300 |
| Knock on Wood rank 2 | 600 |
| Clean Cuts (triple drops) | 1000 |

## Harvest Lumber

The chance of a double log drop is linear in your level:

`chance = level × 0.1%`

so 10% at level 100, 50% at 500 and **100% at 1000**, where it maxes.

## Clean Cuts

Unlocks at **1000**, the maximum level. It is a chance of triple drops. The config sets 50% at level 10,000, which you cannot reach, so the real chance at 1000 is **5%**.

## Tree Feller

Right-click while holding an axe to ready it, then chop a log to trigger it.

| | |
|---|---|
| Unlocks | Level 50 |
| Length | 20 seconds (its cap, reached at level 900) |
| Cooldown | 240 seconds |
| Effect | Fells the whole tree: connected logs within 2 blocks of the trunk, up to 1000 blocks |
| Limit | 1000 blocks per tree |
| Cost | Extra tool durability per block broken |

## Knock on Wood

Unlocks at 300, with a second rank at 600. While Tree Feller is running it can turn up extra loot from the tree you fell - the rank 2 upgrade adds experience orbs to the drops.

## Leaf Blower

| | |
|---|---|
| Unlocks | Level 150 |
| Requires | An axe in hand |
| Effect | Leaves, vines and similar non-wood tree parts break in one hit |
| Area | One block at a time |

Chop a log and the trunk takes one hit; the leaves above it take several. Leaf Blower removes that second part of the job, so clearing a felled tree is a walk down the canopy at one hit per block.

It pairs with Tree Feller: fell the trunk, then sweep the leaves.

## Commands

| Command | What it does |
|---|---|
| `/woodcutting` | Your Woodcutting level, XP and unlocks |
| `/mcstats` | Your levels, XP and power level |
| `/mcrank woodcutting` | Your Woodcutting leaderboard position |
| `/mctop woodcutting` | Top Woodcutting players |

See [mcMMO](mcMMO.md) for parties, credits and the other skills.
