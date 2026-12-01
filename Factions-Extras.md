# Everything Else

The smaller faction commands, all of which are easy to miss because they don't show in the in-game help pages.

## Faction rules: `/f rules`

Your faction can publish its own rules, shown to members and to anyone reading your faction info.

| Command | What it does |
|---|---|
| `/f rules` | Show the rules |
| `/f rules add <rule>` | Add a rule |
| `/f rules set <line> <rule>` | Replace a rule on that line |
| `/f rules remove <line>` | Delete a rule |
| `/f rules clear` | Wipe the list |

## Titles: `/f title`

`/f title <player> [title=]` sets a member's title — the small text next to their name. Colour codes are supported. Titles are cosmetic; they grant nothing.

## Focus: `/f focus`

`/f focus <player>` marks one player as your faction's focus, so their name carries a marker everyone in the faction can see. You can't focus your own members. Useful for calling a target in a fight, or keeping track of a raider.

## Checkpoints: `/f checkpoint`

Set a faction checkpoint, then teleport back to it. It has a **10-second warmup** — the same treatment as `/f warp` — so it isn't an escape button in a fight.

## Map and claims from the map

- `/f map` shows nearby territory as a grid. Chunks are clickable, so you can claim from the map.
- `/f map on` / `/f map off` toggles auto-updating the map as you walk.
- `/f corner` claims the whole buffer from a corner chunk — the fastest way to square off an irregular claim.

## Chat and visibility

| Command | Effect |
|---|---|
| `/f chat` | Switch between faction, ally and public chat |
| `/f global` | Toggle public chat off, so you only see faction chats |
| `/f paypal` | Store your faction's PayPal link, shown in faction info |
| `/f invsee <player>` | Look inside a faction member's inventory |

## What isn't available

A few features that exist in other Factions servers are **not** installed here, even though they appear in the plugin's help text or configuration. Don't plan around them:

- no `/f vault` (physical vault block)
- no `/f weewoo` raid alarm
- no `/f logout` safe-logout
- no `/f wild` random teleport
- no `/f missions`
- no `/f shop` (use EconomyShopGUI's `/shop`)
- no `/f discord`
- no war banners (`/f banner`, `/f tpbanner`)

See [Money & Points](Factions-Money.md) for the bank, and [Commands](Factions-Commands.md) for the full list.
