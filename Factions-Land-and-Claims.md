# Land & Claims

Claiming a chunk protects it from outsiders building or breaking blocks. Who can use things in your claims depends on their permissions.

## Claiming

| Command | What it does |
|---|---|
| `/f claim` | Claims the chunk you're standing in |
| `/f claimline <n>` | Claims a line of chunks in front of you, up to 5 |
| `/f claim radius <r>` | Claims a square of chunks around you, `r` chunks out in every direction (up to 4) |
| `/f claimfill` | Fills in gaps next to your land, up to 25 chunks |
| `/f autoclaim` | Toggles claiming every chunk you walk into |
| `/f map` | Shows the map — you can also click to claim |

A chunk is a **16×16 block** square of the world. Press **F3+G** in game to draw chunk borders, so you can see exactly which chunk you are standing in.

`/f claim radius` fills a **square** of chunks centred on you, `r` chunks out in every direction:

| Radius | Area claimed |
|---|---|
| 1 | just the chunk you're standing in |
| 2 | 5×5 chunks (25) |
| 3 | 7×7 chunks (49) |
| 4 | 9×9 chunks (81) |

Claims don't have to touch each other.

How much land a faction can hold is limited by its power, at **one chunk per point of power**. A player starts with 500 power, so a faction of one can claim up to 500 chunks. Once you have two or more members the faction hits the **1,000-chunk cap** long before power runs out. See [Power](Factions-Power.md).

## Unclaiming

`/f unclaim` releases the chunk you're standing in. `/f unclaimall` releases everything.

## Seeing your land

| Command | What it does |
|---|---|
| `/f seechunk` | Draws the chunk borders around you and shows who owns them |
| `/f showclaims` | Lists your faction's claimed chunks |
| `/f lookup <faction>` | Counts how many chunks a faction has claimed — `Found 42 Claimed Chunk(s) for <faction>` |
| `/f near` | Lists the factions whose land is closest to you |
| `/f map` | Shows nearby claims on a map grid |
| `/f map on` / `/f map off` | Turns the auto-updating map on or off as you walk |

## Homes and warps

| Command | What it does |
|---|---|
| `/f sethome` | Sets the faction home where you're standing. It must be inside your own claims. Costs $500. |
| `/f home` | Teleports you to the faction home. Free. |
| `/f delhome` | Removes the faction home. |
| `/f warp` | Opens the faction warp menu. |
| `/f warp <name>` | Teleports to one of your faction's warps. |
| `/f setwarp <name>` | Creates a warp where you're standing. |
| `/f delwarp <name>` | Deletes a warp. |

The **home** is your base: one per faction, and it can only be set inside land you've claimed. **Warps** are extra named teleport points for things like a farm or a cannon bay. You get **5** per faction, they're free to set and use, and the Warps upgrade in `/f upgrades` raises the limit to 6, 8 or 10.

Teleporting has a warmup: **15 seconds** for `/f home`, **10 seconds** for warps. A warp can have a password (`/f setwarp <name> password=<password>`). Leaders decide which ranks can set and use homes and warps with `/f perm`. You also can't use a home while an enemy is within 32 blocks. See [Relations](Factions-Relations.md) for that and for warping to an ally's warps.

## Checkpoints

| Command | What it does |
|---|---|
| `/f checkpoint set` | Sets a faction checkpoint where you're standing, in your own claims or in the wilderness |
| `/f checkpoint` | Teleports you back to the checkpoint, after a **10-second warmup** |

The faction leader can set a checkpoint. For other members, setting it also checks the Set Warp permission in `/f perm`.

## Who can build where

| Who | Can they build or use things in your land? |
|---|---|
| Your own faction | Yes, if their role allows it (see [Ranks & Upgrades](Factions-Ranks-and-Upgrades.md)) |
| Allies | Only doors, buttons and containers |
| Truce, neutral, enemies | Only containers |

**Containers are open to anyone in a faction** — chests, barrels, hoppers, furnaces, dispensers, shulkers and the like can be opened by any player who belongs to a faction, including enemies. Players with no faction can't open them. If a faction would rather keep theirs shut, its leader can turn the `container` permission off in `/f perm`.

**Claims stay protected while you're offline.** If nobody from the faction is online, other players still can't break in and raid. Being logged off never costs you your base.

## Spawners

Spawners can only be placed inside claimed land, not in the wilderness.

## SafeZone and WarZone

Two areas of the map belong to the server instead of a faction:

- **SafeZone** (gold on the map) — PvP is off.
- **WarZone** (red on the map) — PvP is on.

You can't claim either of them.
