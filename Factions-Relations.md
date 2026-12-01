# Relations

Every faction stands in one of four relations to yours. Your default relation to everyone else is **neutral**.

| Command | Sets your relation to that faction to |
|---|---|
| `/f ally <faction>` | Ally |
| `/f truce <faction>` | Truce |
| `/f neutral <faction>` | Neutral |
| `/f enemy <faction>` | Enemy |

You set the relation **you want**. Allies only happen if both sides choose ally. Enemies only need one side to choose it.

## Limits

| Relation | Max per faction |
|---|---|
| Ally | **1** |
| Truce | **0** — truces are switched off entirely on this server |
| Neutral | unlimited |
| Enemy | unlimited |

With a single ally slot, allying is a real commitment: you can only back one faction at a time. Truces are not available, so `/f truce <faction>` will not work — pick ally, neutral or enemy.

## What each relation means

| Relation | Can damage you? | Can build in your claims? | Can open your containers? |
|---|---|---|---|
| Your faction | No | Yes, if their rank allows | Yes |
| Ally | No | No (same as everyone else) | Yes |
| Truce | In their own land only | No | Yes |
| Neutral | In their own land only | No | Yes |
| Enemy | Yes | No | Yes |

**Containers are open to any player who belongs to a faction**, whatever their relation, so chests, barrels, hoppers and furnaces are raid targets for everyone — set the `container` permission off in `/f perm` if your faction would rather lock them. Players with no faction at all cannot open them.

Neutrals can fight each other on this server, so "neutral" is not a peace agreement — only ally status stops damage outright, and that costs you your only ally slot.

## Ally warps and `/f ahome`

| Command | What it does |
|---|---|
| `/f allywarp <faction> [warp] [password]` | Teleport to one of an allied faction's warps. Aliases: `awarp`, `allyfwarp`, `warpally`. |
| `/f ahome <player>` | Send a player to *their own* faction home. |

**Ally warps.** Only factions you are at least truced with qualify, and since truces are off here, that means your ally. The warp's owner must have allowed their allies to use warps in `/f perm`. If the warp has a password, add it on the end. It has the same 10-second warmup as your own warps.

**`/f ahome`.** This sends the named player to the faction home *they* have set, not yours. It is a way to bring a member back to base, and it moves the target, not you. If the player is offline, or their faction has no home, you get an error instead.

## Enemy territory

Walking into an enemy's land is hostile territory in a literal sense:

- you cannot build, break or use anything there
- teleport commands are refused — `/homes`, `/sethome`, `/tpaccept` and similar are blocked
- you cannot set or use a home while an enemy is within **32 blocks**

## Joining and leaving a fight

- Damage between players is disabled for **3 seconds** after someone logs in
- PvP is off entirely inside peaceful factions' land
- Factionless players can be hit in the open

See [Land & Claims](Factions-Land-and-Claims.md) for the per-chunk permission table and [Ranks & Upgrades](Factions-Ranks-and-Upgrades.md) for how to change what relations are allowed to do.
