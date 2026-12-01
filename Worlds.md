# Worlds

You can play in the **Overworld** and the **Nether**. **The End** is closed for now and will open later.

## World borders

Both worlds have their own square border with the same settings: **10,015 blocks across**, centered at **X 0.5, Z 0.5**. The border sits roughly 5,000 blocks from the center in each horizontal direction, not 10,015.

## Nether scale and portals

The Nether is **1:1** with the Overworld here, not vanilla's 8:1. Overworld **X 800, Z −240** maps to the same X/Z in the Nether. Y doesn't have to match, and Minecraft can still use a nearby portal.

!> **Build portals in wilderness.** PortalGuard blocks new portal formation if the matching Overworld location isn't wilderness. That includes your own faction's claims, other factions' claims, and land marked SafeZone or WarZone in SaberFactions.

That check applies when a portal forms, including when Minecraft tries to create an exit. PortalGuard doesn't separately block travel through an existing portal. Check the Overworld side with `/f map` before picking portal coordinates. See [Land & Claims](Factions-Land-and-Claims.md).

## Spawn and WarZone

The central Overworld has a protected spawn area surrounded by a wider **WarZone**. PvP is off inside the protected spawn area. Outside it but still within the WarZone, PvP is on, but building and TNT are disabled.

WorldGuard's WarZone spans **X −448 to 527** and **Z −432 to 543** across the full Overworld height. The safe spawn area is smaller and elevated, so being under it at the same X/Z doesn't necessarily make you safe.

## Height and bedrock

- **Overworld:** The world spans **Y −64 to 319**. SkyLimitGuard blocks normal block placement at **Y 319**, so use **Y 318 or lower** for ordinary builds. Water, lava and cauldrons are exceptions to the sky-limit block restriction.
- **Nether:** The dimension spans **Y 0 to 255**, with a bedrock roof around **Y 127**. SkyLimitGuard's Overworld rule does not apply there.
- **Flat bedrock:** Paper has flat-bedrock generation enabled by default for these worlds. It's a world-generation setting, so it doesn't flatten terrain that was already generated.
