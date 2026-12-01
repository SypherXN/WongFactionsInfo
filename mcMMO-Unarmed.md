# Unarmed

Unarmed levels from fighting with your bare hands. It adds fist damage, arrow deflection, disarming and a damage ability. It also protects you from being disarmed.

## How you level it

Hit mobs or players with an empty hand to earn Unarmed XP. Unarmed is enabled for both PvE and PvP. Only an empty hand counts: this server does not treat other items as unarmed.

## Levels and XP

Levels run **1 to 1000** in Retro mode, and the XP curve is the same for every skill - it is on the [mcMMO page](mcMMO.md#the-level-curve).

## Breakpoints

| Unlocks | Level |
|---|---|
| Steel Arm Style rank 1 | 1 |
| Berserk | 50 |
| Steel Arm Style ranks 2-20 | 100, then every 50 levels to 1000 |
| Limit Break ranks 1-10 | 100, 200, 300 ... 1000 |
| Arrow Deflect | 200 |
| Disarm | 250 |
| Iron Grip | 600 |

## Steel Arm Style

Adds damage to your fists. There are 20 ranks: rank 2 at level 100, then a new rank every 50 levels up to rank 20 at 1000. The bonus rises with each rank. The config's fixed damage table is switched off here, so this page does not give a per-rank figure.

## Arrow Deflect

Unlocks at 200. A chance to deflect an arrow that hits you.

`chance = 50% × min(level, 1000) / 1000`

| Level | Chance |
|---|---|
| 200 | 10% |
| 500 | 25% |
| 1000 | **50%** |

The maximum is reached at 1000, the level cap.

## Disarm

Unlocks at 250. A chance to knock the weapon out of a **player's** hand.

`chance = 33% × min(level, 1000) / 1000`

| Level | Chance |
|---|---|
| 250 | 8.25% |
| 500 | 16.5% |
| 1000 | **33%** |

The maximum is reached at 1000. Anti-theft is off, so anyone can pick up a disarmed item, not only the player it came from.

## Iron Grip

Unlocks at 600. A chance to stop someone disarming you.

`chance = 100% × min(level, 1000) / 1000`

| Level | Chance |
|---|---|
| 600 | 60% |
| 800 | 80% |
| 1000 | **100%** |

At 1000 you cannot be disarmed.

## Berserk

Right-click with an empty hand to ready it, then hit something to trigger it.

| | |
|---|---|
| Unlocks | Level 50 |
| Length | 20 seconds (its cap, reached at level 900) |
| Cooldown | 240 seconds |
| Effect | Unarmed damage × 1.5 on every hit, on top of your normal damage |

Block Cracker is allowed in the config, so Berserk can also break weak blocks such as stone bricks.

## Limit Break

Ten ranks, one every 100 levels from 100 to 1000. Limit Break raises the damage ceiling on your hits, so a high-rank strike is not clipped before it lands. On this server it is **PvP only** - `AllowPVE` is false in the config, so it does nothing to mobs. The per-rank figures live in the plugin code rather than the server configs, so this page does not quote them.

## Item pickup

While Unarmed is in use, picked-up items go to a free slot instead of your hand slot. If your inventory is full apart from your hand, item pickup is disabled.

## Commands

| Command | What it does |
|---|---|
| `/unarmed` | Your Unarmed level, XP and unlocks |
| `/mcstats` | Your levels, XP and power level |
| `/mcrank unarmed` | Your Unarmed leaderboard position |
| `/mctop unarmed` | Top Unarmed players |

See [mcMMO](mcMMO.md) for parties, credits and the other skills.
