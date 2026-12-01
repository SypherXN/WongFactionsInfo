# Money & Points

Factions has its own bank, separate from your EssentialsX balance, and it pays for faction-wide things on everyone's behalf.

## The faction bank

| Command | What it does |
|---|---|
| `/f money` | Show the faction balance (or another faction's: `/f money b <faction>`) |
| `/f money deposit <amount>` | Move money from your own balance into the faction bank |
| `/f money withdraw <amount>` | Move money from the faction bank into your own balance |
| `/f money ff <amount> <faction> <faction>` | Transfer from one faction bank to another |
| `/f money fp <amount> <faction> <player>` | Send faction bank money to a player |
| `/f money pf <amount> <player> <faction>` | Send a player's money into a faction bank |

`/f bank` works as an alias, and `b`, `d`, `w` are short forms of balance, deposit and withdraw.

**Any member can withdraw** from the faction bank on this server, and the bank pays faction costs automatically — claims, homes, upgrades. If the bank has money in it, it is spendable by everyone in the faction, so deposit only what you'd trust your newest recruit with.

## What things cost

| Action | Cost |
|---|---|
| Create a faction | $25,000 |
| Claim or unclaim a chunk | Free |
| Set the faction home | $500 |
| Use the faction home | Free |
| `/f upgrades` | $500k – $6M per level, see [Ranks & Upgrades](Factions-Ranks-and-Upgrades.md) |
| TNT bank | Free to use |

You start with $5,000, so founding a faction means saving up first — joining someone else's is free.

## Points

`/f points` shows your faction's points. Upgrades are **not** bought with points on this server — they cost money out of the faction bank — so points currently sit unused by the upgrade menu.

Points are read-only for players: `/f points` shows the faction total. The admin commands for changing them (`pointsadd`, `pointsset`, `pointsremove`) are **not registered** on this server, so points can't be adjusted in game.

## Getting money in

Faction money comes from players: sell to `/shop` (EconomyShopGUI), win events, or have members deposit. There is no passive faction income. Keep the bank topped up before a war — an empty bank means nobody can afford upgrades mid-fight.

The bank itself is SaberFactions, and it moves the same Vault economy balance you use for `/bal` and `/pay` — nothing is converted, it's your normal money sitting in the faction's pot.
