# Spawners

A spawner makes mobs for you, and the drops from those mobs can be sold in the [shop](Making-Money-Shop.md). Spawners are stacked and managed by **WildStacker**.

## Stacking

Place spawners of the same type next to each other (within 1 block) and they merge into one. The spawner shows a hologram such as `x5 Zombie`, and each stacked spawner spawns more mobs. A single stack holds up to **10** spawners.

Mobs stack too, so a busy spawner produces a few large stacks of mobs instead of lots of separate ones. This keeps the server running smoothly.

## Getting spawners

- Mine one with a **Silk Touch** pickaxe. The spawner goes straight into your inventory.
- Without Silk Touch, breaking a spawner drops nothing.

## Buying spawners

Run `/specialshop` and select **Spawners**. This is a **DeluxeMenus** menu, separate from the regular `/shop`. The table lists the prices shown in the menu. Some listings may require a higher balance than the displayed price.

| Spawner | Listed price | Recommended kill method |
|---|---:|---|
| Iron Golem | $6,000,000 | AFK — use a lava blade; golems don't take fall damage |
| Blaze | $6,000,000 | Manual — kill them yourself for blaze rods |
| Wither Skeleton | $5,000,000 | Manual — use Looting if you're farming skulls |
| Breeze | $3,000,000 | Manual — kill them yourself for breeze rods |
| Guardian | $1,200,000 | AFK or manual — use an automatic kill chamber for drops, or finish them yourself with Looting |
| Enderman | $600,000 | Manual — use a sheltered kill chamber and Looting for pearls |
| Zombie | $200,000 | AFK — fall chute or lava chamber |
| Skeleton | $150,000 | AFK — fall chute or lava chamber |
| Spider | $150,000 | AFK — fall chute or lava chamber they can't climb out of |
| Witch | $90,000 | AFK — a fall chute is more reliable because witches can drink Fire Resistance potions |
| Sheep | $80,000 | Manual — shear for wool, or kill for mutton |
| Chicken | $55,000 | AFK — use a lava chamber; chickens don't take fall damage |
| Cow | $50,000 | AFK — fall chute or lava chamber |
| Creeper | $45,000 | AFK — fall chute or lava chamber |
| Pig | $30,000 | AFK — fall chute or lava chamber |

**AFK** means staying close enough to keep the spawner active while a kill chamber handles the mobs and hoppers collect the drops. WildStacker is configured to kill whole stacks when mobs die from fall, lava, fire, or magma-block damage. A fall chute is just one option. If you use lava, keep the collection area below and clear of the lava so it doesn't burn the drops. Fire can also cook meat, so check whether `/shop` buys the cooked version.

**Chunk loaders:** You can use a WildLoaders chunk loader to keep an AFK farm loaded. Place it near your spawners, in the same chunk: the standard loader only keeps its own chunk loaded. Keeping the chunk loaded isn't the same as keeping the spawner active, so test whether your farm keeps producing before leaving the area.

**Manual** means landing the killing blow yourself, which matters for player-kill drops and lets you use Looting. Test your chamber and check the drops before scaling it up.

## Placing them

Spawners can only be placed inside claimed land. See [Land & Claims](Factions-Land-and-Claims.md).

## Spawner value

Your spawners count towards `/ftop spawners`. See [Faction Top](Factions-Faction-Top.md).
