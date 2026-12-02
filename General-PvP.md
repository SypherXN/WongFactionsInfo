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

Hitting another player or being hit by one tags you for **25 seconds**, shown on your action bar. **CombatGuard** also tags you when a Zoryth boss damages you. While tagged:

- Teleport commands are blocked, including `/home`, `/spawn`, `/warp`, `/tpa`, `/back` and `/f home`
- Ender pearls, chorus fruit and totems are blocked
- Elytra gliding and fireworks are blocked
- You can't open your inventory
- CombatGuard keeps flight disabled, including flight from the CrazyEnchantments **Wings** enchantment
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

## Armour durability

**DurabilityModifier** slows wear on equipped armour. Each piece is handled separately and can lose **at most 1 durability point per damage event**. This changes item wear, not the damage you take. Shields and elytra are unaffected.

## Explosion damage

**BlastGuard** prevents end crystals, respawn anchors and exploding beds from damaging players. It does not stop those explosions from breaking blocks or change TNT and creeper damage. Normal claim and world rules still apply.
