# TNT Bank

Every faction has a TNT bank. It stores TNT for the faction as a whole, so members don't have to carry a stack each into a raid — you deposit once, and everyone can pull from it when it counts.

## The commands

| Command | What it does |
|---|---|
| `/f tnt` | Show the balance: `Your faction has 4,120/1,000,000 tnt in the tnt bank.` |
| `/f tnt add <amount>` | Deposit that many TNT from **your inventory** into the bank |
| `/f tnt take <amount>` | Withdraw that many TNT from the bank into **your inventory** |
| `/f tntfill <radius> <amount>` | Fill every dispenser within `radius` blocks with `amount` TNT |

`/f tnt add 64` moves 64 TNT from your inventory to the bank. `/f tnt take 64` moves them back. Both only work with whole positive numbers, and both fail rather than partially complete:

- depositing more than you're carrying — *"Not enough tnt in tnt inventory."*
- depositing past the bank limit — *"This exceeds the bank limit!"*
- withdrawing more than the bank holds — *"Not enough tnt in bank."*
- withdrawing into a full inventory — *"Not enough space in your inventory."*

## Total fill

`/f tntfill <radius> <amount>` is the reason the bank exists. Stand in the middle of your cannon array, and every dispenser within `radius` blocks gets loaded with `amount` TNT in one command.

| Limit | Value |
|---|---|
| Max radius | 64 blocks |
| Max amount | 256 TNT per dispenser |

It uses **your own TNT first**. If you don't have enough in your inventory and your rank is allowed to, the rest comes out of the faction bank — you'll see *"Tnt will be used from the faction bank because you dont have the specified amount in your inventory and you are a [role]"*. If the bank can't cover it either, you get *"You do not have enough tnt in your tnt bank to fill that amount."*

When it finishes it reports what it did: *"Filled 512 Tnt in 8 dispensers"*. If there were no dispensers in range, nothing is spent.

## Bank limit

Every faction starts with room for **1,000,000 TNT**. That's far more than a `tntfill` run spends, but on a big cannon array it adds up, so the **TNT Bank** upgrade in `/f upgrades` raises the ceiling:

| Upgrade level | Bank limit | Cost |
|---|---|---|
| none | 1,000,000 | — |
| 1 | 5,000,000 | $2,000,000 |
| 2 | 10,000,000 | $4,000,000 |
| 3 | 25,000,000 | $6,000,000 |

Nothing is lost by leaving TNT in the bank.

Disbanding is the one exception: if the faction still has TNT banked, `/f disband` asks you to confirm, and warns that the TNT will be lost.

## Who can use it

Two permissions in `/f perm`, per relation and per rank:

| Permission | Covers |
|---|---|
| `tntbank` | `/f tnt`, `/f tnt add`, `/f tnt take` |
| `tntfill` | `/f tntfill` |

Each rank, and each relation (ally, truce, neutral, enemy), has its own `tntbank` and `tntfill` switch, so a leader decides who reaches the bank. See [Ranks & Upgrades](Factions-Ranks-and-Upgrades.md) for how `/f perm` works.
