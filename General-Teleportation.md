# Teleportation

Every teleport waits **5 seconds** before it fires, and you can use one every **30 seconds**. These come from **EssentialsX**.

## Homes

| Command | What it does |
|---|---|
| `/sethome [name]` | Save a home where you're standing |
| `/home [name]` | Teleport to a home |
| `/delhome <name>` | Delete a home |
| `/renamehome <name> <new name>` | Rename a home |

You can have **3** homes. If you have none, `/home` does nothing. Your faction home is separate: see [Land & Claims](Factions-Land-and-Claims.md).

## Spawn and warps

| Command | What it does |
|---|---|
| `/spawn` | Teleport to spawn |
| `/warp` / `/warp list` | List the warps you can use |
| `/warp crates` | Go to the crate area, see [Crates](Gambling-Crates.md) |

Factions also has its own faction warps. See [Land & Claims](Factions-Land-and-Claims.md).

## Random teleport

`/tpr` sends you to a random spot in the overworld. Oceans and rivers are skipped.

## Teleporting to players

| Command | What it does |
|---|---|
| `/tpa <player>` | Ask to teleport to them |
| `/tpahere <player>` | Ask them to teleport to you |
| `/tpaccept` / `/tpdeny` | Answer a request |
| `/tpacancel` | Cancel your own request |
| `/tptoggle` | Stop receiving requests |

Requests expire after **60 seconds**.

## Going back

`/back` returns you to where you were before your last teleport.

## While in combat

Teleporting is blocked while you are combat tagged, including `/home`, `/spawn`, `/warp`, `/tpa`, `/tpr`, `/back` and `/f home`. See [PvP](General-PvP.md).
