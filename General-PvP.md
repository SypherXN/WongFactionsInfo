# PvP

PvP is handled by **PvPManager**. Players can fight each other by default, subject to land rules in [Defending Your Base](Factions-Defending.md) and [Worlds](Worlds.md).

## Commands

| Command | What it does |
|---|---|
| `/pvp` | Toggle your PvP on or off (15 second cooldown) |
| `/pvpstatus [player]` | Check someone's PvP status |
| `/pvptag` | See how long your combat tag has left |

PvP is forced on in the spawn warzone, whatever your toggle says.

## Combat tag

Hitting a player or being hit tags you for **25 seconds**, shown on your action bar. While tagged:

- Teleport commands are blocked, including `/home`, `/spawn`, `/warp`, `/tpa`, `/back` and `/f home`
- Ender pearls, chorus fruit and totems are blocked
- Elytra gliding and fireworks are blocked
- You can't open your inventory
- Your flight is turned off
- You can't run into a safe zone: you're pushed back

Ender pearls renew your tag, and wind charges and tridents do too.

## Logging out

If you log out while tagged you are killed and **drop your inventory, armour and XP**.

## Cooldowns

| Item | Cooldown |
|---|---|
| Ender pearl (in combat) | 10 seconds |
| Wind charge (in combat) | 5 seconds |
| Golden apple | 30 seconds |
| Enchanted golden apple | 5 minutes |
