# Fly & Stealth

`/f fly` gives you creative-style flight, and it is deliberately fragile. It cuts out the moment something can hit you, and it comes back on its own.

## How flight works

| Rule | Detail |
|---|---|
| Where you can fly | Your own faction's claims, and allied land |
| Where you can't | Any other faction's territory — *"Cannot fly in territory of [faction]"* |
| Auto re-enable | Fly turns itself back on when you're somewhere you're allowed to fly again |
| Enemies nearby | An enemy player within range disables your flight; the check runs every second |
| Player damage | Taking damage from a player disables flight |
| Mob or fall damage | Does **not** disable flight |
| After losing flight | 10 seconds of no fall damage, so a mid-air cut-out isn't a death sentence |
| Cooldown | 10 seconds of combat before flight re-enables |
| Ender pearls | Allowed while flying (the plugin has that block turned off) |

So the practical answer to "why did my flight stop" is almost always one of: you crossed into someone else's land, an enemy came within range, or someone hit you.

## Stealth

`/f stealth` is meant to stop you from switching off other players' flight — a hit-and-run tool.

Be aware that this server disables flight whenever an enemy is nearby, which the plugin itself flags as making stealth redundant. Treat flight as unusable anywhere an enemy can see you, with or without stealth.

## Interaction with combat

Flight is a convenience, not an escape. Because player damage cuts it and the re-enable is on a 10-second timer, running from a fight in the air doesn't work — though you can still pearl away.

Related: [Explosions & TNT](Factions-Explosions.md) for what can reach you in a claim, and [Land & Claims](Factions-Land-and-Claims.md) for who owns the ground under you.
