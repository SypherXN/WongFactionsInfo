# Ranks & Upgrades

## Ranks

Five ranks, from bottom to top:

| Rank | What they can do by default |
|---|---|
| **Recruit** | Build, break, use doors/buttons/levers, open containers, pick up items, set and use the faction home and warps |
| **Member** | All of the above, plus place and use spawners, plus faction fly |
| **Moderator** | Everything except banning, disbanding and promoting others |
| **Coleader** | Everything, including promoting others and disbanding |
| **Leader** | Everything, and only the leader can hand the faction over |

Everyone joins as a **Recruit**. The leader and co-leaders can promote people, using:

- `/f promote <player>` — move someone up one rank
- `/f demote <player>` — move them down one rank
- `/f mod <player>` / `/f coleader <player>` — jump straight to that rank
- `/f leader <player>` / `/f owner <player>` — hand over the faction

Making someone a leader is not something you can undo from the role menu, so be sure.
Co-leaders can also disband a faction - only the leader can hand it over.

## Titles

`/f title <player> [title]` sets a member's cosmetic title, the text shown next to their name. Leave out the title to clear it.

## Custom permissions

The rank table above is only the starting point. A leader can change what any rank is allowed to do, and what allies, truces, neutrals and enemies are allowed to do in your land, using `/f perm`.

There is a set of switches per relation. They cover:

- **Building and breaking** — placing and destroying blocks, and whether trying damages the player (`painbuild`)
- **Interacting** — doors, trapdoors, buttons, levers, containers (chests, barrels, hoppers, furnaces), picking items up off the ground, `frostwalk`
- **Claiming** — claiming and unclaiming land (`territory`)
- **People** — inviting, kicking, promoting, banning, disbanding
- **Faction features** — the faction home, setting warps and using warps, fly, the faction chest, the TNT bank, `tntfill`, `check` and `drain`
- **Audit** — whether the rank can see the faction log

Anything you don't switch on stays denied, so a rank can never do something the leader hasn't allowed. Changes apply immediately and only affect your own faction.

## Upgrades

`/f upgrades` spends **faction bank money** on permanent buffs for the whole faction. Twelve are enabled:

| Upgrade | Effect | Levels | Cost |
|---|---|---|---|
| Growth Speed | Crops and saplings grow faster in claims | 10/20/30% | $250k / $500k / $750k |
| Reinforced Armor | Take less armour damage | −10/15/20% | $500k / $1M / $2M |
| Damage Increase | Deal more melee damage | +3/5/7% | $2M / $4M / $8M |
| Damage Reduction | Take less damage inside your claims | −3/5/7% | $2M / $4M / $8M |
| EXP Drop Rate | More XP from monsters | 1.5× / 2× / 2.5× | $2M / $4M / $6M |
| TNT Bank | Bigger faction TNT limit: 1M → 5M / 10M / 25M | 3 | $2M / $4M / $6M |
| Warps | More faction warps: 5 → 6 / 8 / 10 | 3 | $500k / $1M / $2M |
| Spawn Rate | Spawners fire faster | −10/20/30% delay | $2M / $4M / $6M |
| Faction Members | Raise the member limit | 10 / 15 / 20 | $2M / $4M / $8M |
| Faction Chest | More rows in the faction chest | 2 / 3 / 4 rows | $500k / $1M / $2M |
| Fall Damage | Fall damage off in all your claims | — | $1.5M (once) |
| Unbreakable Redstone | Water no longer breaks your redstone | — | $500k (once) |

The prices above are the live server configuration. A few other entries in the in-game menu still display older prices, so trust this table.

**The Warps upgrade raises your cap.** Every faction starts with **5** warps. Level 1 takes it to 6, level 2 to 8 and level 3 to 10.
