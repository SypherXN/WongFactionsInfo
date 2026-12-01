# Swords

Swords levels from fighting with a sword. It adds damage and on-hit effects: bleeding, counter-attacks and a sword ability that hits everything around you.

## How you level it

Hit mobs or players with a sword to earn Swords XP. Swords is enabled for both PvE and PvP.

## Levels and XP

Levels run **1 to 1000** in Retro mode, and the XP curve is the same for every skill - it is on the [mcMMO page](mcMMO.md#the-level-curve).

## Breakpoints

| Unlocks | Level |
|---|---|
| Rupture rank 1 | 1 |
| Serrated Strikes | 50 |
| Limit Break ranks 1-10 | 100, 200, 300 ... 1000 |
| Rupture rank 2 | 150 |
| Counter Attack | 200 |
| Stab rank 1 | 750 |
| Rupture rank 3 | 750 |
| Rupture rank 4 | 900 |
| Stab rank 2 | 1000 |

## Rupture

A chance on each hit to make the target bleed for **5 seconds**. The bleed ticks twice a second, ignores armour and absorption, and lasts the same against mobs and players.

| Rank | Level | Chance per hit | Damage per tick (mobs) | Damage per tick (players) |
|---|---|---|---|---|
| 1 | 1 | 15% | 0.5 | 0.1 |
| 2 | 150 | 33% | 0.75 | 0.15 |
| 3 | 750 | 40% | 0.9 | 0.2 |
| 4 | 900 | 66% | 1 | 0.3 |

Over the full 5 seconds that is 10 ticks: 5 damage to a mob at rank 1 and 10 at rank 4, or 1 and 3 against a player.

## Stab

Adds flat damage to every sword hit. The config sets a base of 1.0 and a per-rank multiplier of 1.5, so rank 1 adds 2.5 damage and rank 2 adds 4.0.

## Counter Attack

Unlocks at 200. When you are hit, you have a chance to deal back half the damage to the attacker.

`chance = 30% × min(level, 1000) / 1000`

| Level | Chance |
|---|---|
| 200 | 6% |
| 500 | 15% |
| 1000 | **30%** |

The maximum is reached at 1000, the level cap.

## Serrated Strikes

Right-click while holding a sword to ready it, then hit something to trigger it.

| | |
|---|---|
| Unlocks | Level 50 |
| Length | 10 seconds (its cap, reached at level 400) |
| Cooldown | 240 seconds |
| Effect | Every mob in the area takes a quarter of the hit's damage, and the hit applies Rupture |
| Cost | Extra sword durability per hit |

## Limit Break

Ten ranks, one every 100 levels from 100 to 1000. Limit Break raises the damage ceiling on your hits, so a high-rank strike is not clipped before it lands. On this server it is **PvP only** - `AllowPVE` is false in the config, so it does nothing to mobs. The per-rank figures live in the plugin code rather than the server configs, so this page does not quote them.

## Commands

| Command | What it does |
|---|---|
| `/swords` | Your Swords level, XP and unlocks |
| `/mcstats` | Your levels, XP and power level |
| `/mcrank swords` | Your Swords leaderboard position |
| `/mctop swords` | Top Swords players |

See [mcMMO](mcMMO.md) for parties, credits and the other skills.
