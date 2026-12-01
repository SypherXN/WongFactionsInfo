# Defending Your Base

Check your claims for gaps, keep valuables safe, and mark a raider for your faction to track.

## Check your walls: `/f check`

`/f check` is a four-part audit of your own claims.

| Subcommand | What it does |
|---|---|
| `/f check walls` | Walks your claim borders and reports gaps in the wall — the holes a cannon, an ender pearl or a ladder will find |
| `/f check buffers` | Reports what's in your buffer ring, the layer outside your wall |
| `/f check settings` | The check system's own settings screen |
| `/f check leaderboard` | The check leaderboard |

Run `walls` and `buffers` after every build change. A single missed block in a wall is the whole raid.

## Faction chest: `/f chest`

A virtual chest that **cannot be raided**. It starts at **1 row** and the Faction Chest upgrade in `/f upgrades` adds more.

Anything you can't afford to lose goes here rather than in a world chest — because, as the relations table shows, real containers are open to any player who belongs to a faction.

## Faction log: `/f audit`

Shows the faction's activity log — who joined, left, was kicked, was promoted, who claimed or unclaimed land. Requires the `audit` permission in `/f perm`. Check it when land or members change unexpectedly.

## Focus

`/f focus <player>` marks one player as your faction's focus. The marker requires the faction scoreboard, which is off by default. Turn it on with `/f sb`.

Use it to call a target in a fight, or to keep track of a raider.

- You can't focus members of your own faction.
- Run `/f focus` on the same player again to clear the focus.

## Notification and access switches

| Command | Effect |
|---|---|
| `/f notifications` | Toggle the messages you get when your claims are entered or changed |
| `/f open` | Make your faction open, so anyone can join without an invite. Handy for recruiting, dangerous for a base |
| `/f showclaims` | List every chunk your faction holds |

Leave `/f open` off unless you actually want strangers walking into your claims.

## Offline protection

Two rules do most of the work while you're logged off:

- **Claims can't be broken while nobody from the faction is online.** Logging off never costs you the base.
- **TNT is disabled in your claims while nobody is online.** See [Explosions & TNT](Factions-Explosions.md).

The flip side: while you *are* online, your base is fair game for TNT.

## The territory panel

Walk into another faction's land and a panel appears for **7 seconds** showing that faction's power, claimed chunks, member count, online count, leader, whether it's open, whether it's **raidable**, and how many warps it has.

`raidable` is the one to read before you commit — it tells you whether the faction can currently be claimed over.

See [Fly & Stealth](Factions-Fly.md) for how to move around your own land, and [Relations](Factions-Relations.md) for who is allowed in.
