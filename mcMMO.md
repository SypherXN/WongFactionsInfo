# mcMMO

mcMMO turns the things you already do - mining, chopping, farming, fighting, fishing, brewing, repairing - into skills that level up and give you passive bonuses and active abilities. You do not do anything special to level: play normally and the skills rise.

It adds **19 skills**. Each has its own level, its own unlocks, and a page here explaining its breakpoints and the maths behind them.

## The skills

| Skill | What it does |
|---|---|
| [Mining](mcMMO-Mining.md) | Bonus drops from stone and ores, Super Breaker and Blast Mining |
| [Excavation](mcMMO-Excavation.md) | Bonus drops when digging, and Giga Drill Breaker |
| [Woodcutting](mcMMO-Woodcutting.md) | Bonus logs, Tree Feller and leaf clearing |
| [Herbalism](mcMMO-Herbalism.md) | Bonus crops, Green Terra, auto-replanting |
| [Fishing](mcMMO-Fishing.md) | Better catches, treasure and Shake |
| [Swords](mcMMO-Swords.md) | Bleeding, counter-attacks, Serrated Strikes |
| [Axes](mcMMO-Axes.md) | Armour damage and Skull Splitter |
| [Unarmed](mcMMO-Unarmed.md) | Fist damage, disarm, Berserk |
| [Archery](mcMMO-Archery.md) | Bow damage, daze, arrow retrieval |
| [Crossbows](mcMMO-Crossbows.md) | Crossbow damage and bolts |
| [Tridents](mcMMO-Tridents.md) | Trident damage and throwing |
| [Maces](mcMMO-Maces.md) | Mace damage and armour breaking |
| [Spears](mcMMO-Spears.md) | Spear damage and reach |
| [Acrobatics](mcMMO-Acrobatics.md) | Fall damage reduction and dodging |
| [Taming](mcMMO-Taming.md) | Better pets and Call of the Wild |
| [Repair](mcMMO-Repair.md) | Repair gear on an anvil with iron blocks |
| [Salvage](mcMMO-Salvage.md) | Break gear down into materials on an anvil |
| [Smelting](mcMMO-Smelting.md) | Longer fuel burn, double smelts and more XP |
| [Alchemy](mcMMO-Alchemy.md) | Faster brewing and higher-tier ingredients |

## The level curve

The server uses Retro mode. Level **1,000** is a common unlock and comparison point, not a server-wide skill cap. For skills that level directly from XP, the XP needed to go up a level is:

`XP = 1020 + 20 × level`

| Level | XP for the next level |
|---|---|
| 0 | 1,020 |
| 100 | 3,020 |
| 500 | 11,020 |
| 999 | 21,000 |

Getting one skill to 1000 takes **11,010,000 XP**. **Power level** is all 19 skills added together, and it has no cap.

Abilities, bonus drops and every other unlock scale with the level, so the high-end numbers in the skill pages assume 1000. Where a config caps a bonus before 1000, the page says so.

## Parties

A party shares XP with everyone nearby.

| Command | What it does |
|---|---|
| `/party create <name>` | Start a party |
| `/party invite <player>` | Invite someone |
| `/party accept` | Accept the invite |
| `/party join <player>` | Join a player's party |
| `/party quit` | Leave |
| `/party chat` | Toggle party chat (`/pc`) |
| `/party teleport <player>` | Teleport to a party member |

Parties hold **10** players, party members cannot hurt each other, and XP is shared with members within **75 blocks**. The share is `your XP / party size × 1.5`, so a pair gets 75% each and a group of five 30% each - the party as a whole always earns 1.5× what one player would. Features unlock with the party's own level: chat at 1, teleport at 2, alliance at 5, item sharing at 8, XP sharing at 10.

## Commands

| Command | What it does |
|---|---|
| `/mcstats` | Your levels, XP and power level |
| `/mmopower` | Your power level |
| `/mcrank [player]` | A player's rank in each skill |
| `/mctop <skill> [page]` | Top players for a skill |
| `/mcability` | Toggle arming abilities on right-click |
| `/mccooldown` | Show your ability cooldowns |

## Credits

Credits from [Notes, Bottles & Credits](Making-Money-Withdraw.md) can be spent on the skills in the redeem menu: one credit is one level in the selected skill. `/mcmmocredits` shows your balance and `/mcmmoredeem` opens the menu. Salvage, Smelting and Spears aren't listed.

Levels themselves give no items or money - the unlock is the bonus or ability. There are no level-up rewards on this server.
