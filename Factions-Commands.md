# Factions: Commands

`/f` is short for `/factions` — both work. Run `/f help` in game for the full list.

## Faction management

| Command | What it does |
|---|---|
| `/f create <tag>` | Create a faction. Costs $25,000. |
| `/f join <faction>` | Join an existing faction. |
| `/f leave` | Leave your faction. |
| `/f disband` | Delete your faction (leader only). |
| `/f description <text>` | Set the faction description. |
| `/f tag <tag>` | Rename your faction (3–10 characters). |

## Claims

| Command | What it does |
|---|---|
| `/f claim` | Claim the chunk you're standing in. |
| `/f claimline` | Claim a line of chunks in the direction you're facing. |
| `/f claim radius <r>` | Claim a square of chunks around you — `r` chunks out in every direction, up to 4 (a 9×9 area, 81 chunks) |
| `/f claimfill` | Fill the gaps between your claims. |
| `/f autoclaim` | Claim every chunk you walk into. |
| `/f autounclaim` | Unclaim every chunk you walk into, until you turn it off. |
| `/f unclaim` | Unclaim the chunk you're standing in. |
| `/f unclaimfill` | Unclaim a contiguous run of your claims, up to the server's limit. |
| `/f unclaimall` | Unclaim everything. |
| `/f map` | Show nearby claims on your map. |
| `/f map on` / `/f map off` | Turn the auto-updating map on or off as you walk. |
| `/f seechunk` | Draw the chunk border you're standing in. |
| `/f showclaims` | List all of your faction's claims. |

## Teleportation

| Command | What it does |
|---|---|
| `/f sethome` | Set the faction home. Must be inside your own claims, costs $500. |
| `/f home` | Teleport to the faction home. |
| `/f delhome` | Remove the faction home. |
| `/f warp` | Open the faction warp menu. |
| `/f warp <name>` | Use one of your faction's warps. |
| `/f setwarp <name>` | Create a warp where you're standing. |
| `/f delwarp <name>` | Delete a warp. |
| `/f allywarp <faction> [warp] [password]` | Use a warp belonging to an allied or truced faction. |
| `/f ahome <player>` | Send a faction member to their faction home. |
| `/f checkpoint set` | Set a faction checkpoint in your own claims or the wilderness. |
| `/f checkpoint` | Teleport back to your faction checkpoint. |

`/f allywarp` also answers to `awarp` and `allyfwarp`. You need to be at least **truced** with the faction whose warp you're using.

The **home** is your base - one per faction, and it has to be inside your own claims. **Warps** are extra named points, up to **5** per faction, free to set and use. The Warps upgrade in `/f upgrades` raises that to 6, 8 or 10.

`/f home` has a **15-second warmup**, warps and checkpoints **10 seconds**. Leaders decide who can set and use homes and warps with `/f perm`. See [Land & Claims](Factions-Land-and-Claims.md#checkpoints) for checkpoint permissions.

## Roster management

| Command | What it does |
|---|---|
| `/f invite <player>` | Invite someone. |
| `/f deinvite <player>` | Cancel an invite. |
| `/f showinvites` | See your pending invites. |
| `/f kick <player>` | Remove a member. |
| `/f promote <player>` | Move someone up a rank. |
| `/f demote <player>` | Move someone down a rank. |
| `/f coleader <player>` | Make someone co-leader. |
| `/f mod <player>` | Make someone a moderator. |
| `/f owner <player>` | Hand over leadership. |
| `/f role <player> <role>` | Set someone's role directly. |
| `/f reserve <tag> <player>` | Reserve a faction tag for a player before they found it. |
| `/f ban <player>` | Ban someone from your faction so they can't rejoin (leader). |
| `/f unban <player>` | Lift a faction ban (leader). |
| `/f banlist [faction]` | Show a faction's ban list. |

## Chat

| Command | What it does |
|---|---|
| `/f chat` | Talk in faction chat. |
| `/f togglealliancechat` | Switch to ally chat, so only allies and truces see what you type. |
| `/f logins` | Toggle login/logout notifications for your faction members. |
| `/f rally` | Send your coordinates to the whole faction as a rally point. |
| `/f global` | Toggle public chat off so you only see faction chats. |
| `/f title <player> [title]` | Set a member's title, shown next to their name. Leave out the title to clear it. See [Ranks & Upgrades](Factions-Ranks-and-Upgrades.md#titles). |

## Diplomacy

| Command | What it does |
|---|---|
| `/f ally <faction>` | Request or accept an alliance. |
| `/f truce <faction>` | Request or accept a truce. |
| `/f neutral <faction>` | Set neutral standing. |
| `/f enemy <faction>` | Mark a faction as an enemy. |
| `/f friendlyfire` | Toggle friendly fire between members. |

## Info

| Command | What it does |
|---|---|
| `/f show [faction]` | Show a faction's details. |
| `/f list` | List factions on the server. |
| `/f top` | Faction leaderboards. |
| `/f power` | Your power, and your faction's. |
| `/f status` | Your faction's current state at a glance. |
| `/f near` | List nearby factions. |
| `/f coords` | Coordinates of your claims. |
| `/f rules` | Show your faction's own rules (`add`, `set`, `remove`, `clear`). |
| `/f sb` | Toggle the faction scoreboard. |
| `/f notifications` | Toggle faction notifications. |
| `/f audit` | Show the faction activity log. |
| `/f paypal` | View your faction's PayPal link. |

## Faction settings

| Command | What it does |
|---|---|
| `/f perm` | Open the permissions editor. |
| `/f upgrades` | Open the faction upgrades shop. |
| `/f open` | Let anyone join without an invite. |
| `/f focus <player>` | Mark a target for your faction. See [Defending Your Base](Factions-Defending.md#focus) for how to show or clear the marker. |

## Storage and bank

| Command | What it does |
|---|---|
| `/f chest` | Open your faction's virtual chest. It can't be raided. Starts at 1 row; the Faction Chest upgrade adds more. |
| `/f viewchest <faction>` | Look inside another faction's chest. |
| `/f money` / `/f bank` | Faction bank: `b`, `d <amount>`, `w <amount>`, `ff`, `fp`, `pf`. See [Money & Bank](Factions-Money.md). |
| `/f tnt` / `/f tnt add <amount>` / `/f tnt take <amount>` | Check, deposit into or withdraw from your faction's TNT bank. |
| `/f tntfill <radius> <amount>` | Load every dispenser in range from the TNT bank. See [TNT Bank](Factions-TNT-Bank.md). |

## Defence and movement

| Command | What it does |
|---|---|
| `/f check <walls/buffers/settings/leaderboard>` | Audit your own base. See [Defending Your Base](Factions-Defending.md). |
| `/f invsee <player>` | View a faction member's inventory. |
| `/f fly` | Toggle faction flight. See [Fly & Stealth](Factions-Fly.md). |
| `/f stealth` | Enter stealth mode so you don't disable enemies' flight. |
| `/f stuck` | Teleport out if you're trapped. |
