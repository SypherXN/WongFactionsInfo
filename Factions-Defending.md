# Defending Your Base

Check your claims for gaps, keep valuables safe, and mark a raider for your faction to track.

## Check your walls and claims

Walk your walls and the surrounding defences yourself after changing the build. Use `/f showclaims` to list your faction's claimed chunks, and press **F3+G** to see chunk borders as you check for gaps. See [Base Building Rules](Base-Building-Rules.md) for the limits on your base and defences.

## Faction chest: `/f chest`

A virtual chest that **cannot be raided**. It starts at **1 row** and the Faction Chest upgrade in `/f upgrades` adds more.

Use it for valuables you want to share with your faction rather than leaving them in a world chest. The faction chest rejects spawners and cookies.

## Focus

`/f focus <player>` marks one player as your faction's focus. The marker requires the faction scoreboard, which is off by default. Turn it on with `/f sb`.

Use it to call a target in a fight, or to keep track of a raider.

- You can't focus members of your own faction.
- Run `/f focus` on the same player again to clear the focus.

## Offline protection

Two rules do most of the work while you're logged off:

- **Claims can't be broken while nobody from the faction is online.** Logging off never costs you the base.
- **TNT is disabled in your claims while nobody is online.** See [Explosions & TNT](Factions-Explosions.md).

The flip side: while you *are* online, your base is fair game for TNT.

## The territory panel

Walk into another faction's land and a panel appears for **7 seconds** showing that faction's power, claimed chunks, member count, online count, leader, whether it's open, whether it's **raidable**, and how many warps it has.

`raidable` is the one to read before you commit — it tells you whether the faction can currently be claimed over.

See [Fly & Stealth](Factions-Fly.md) for how to move around your own land, and [Relations](Factions-Relations.md) for who is allowed in.
