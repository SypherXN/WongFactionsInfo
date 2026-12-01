# Crazy Enchantments

Crazy Enchantments adds **160 custom enchantments** on top of vanilla enchanting, in five tiers. They go on gear as books, exactly like an enchanted book, and they can be removed, upgraded, protected and recycled.

## Tiers

| Tier | Enchantments | Book price (XP points) | Book success | Book destroy | Book level |
|---|---|---|---|---|---|
| [Simple (Common)](Gear-Enchantments-Simple.md) | 18 | 1,500 | 40-90% | 0-10% | I-II |
| [Unique](Gear-Enchantments-Unique.md) | 28 | 5,000 | 35-70% | 10-25% | II-III |
| [Elite](Gear-Enchantments-Elite.md) | 42 | 25,000 | 25-50% | 15-35% | III-V |
| [Ultimate](Gear-Enchantments-Ultimate.md) | 38 | 70,000 | 1-20% | 15-90% | I-VIII |
| [Legendary](Gear-Enchantments-Legendary.md) | 34 | 100,000 | 1-15% | 20-95% | I-X |

Every book is rolled when it is made: a **success** rate, a **destroy** rate and the level it will apply. Higher tiers are worth more but the rolls get harsher - a Legendary book can fail 80% of the time, and if it does there is up to a 95% chance your item is destroyed instead of just losing the book. Check both numbers with right-click before you use it.

## Getting books

- **`/ce` shop** - buy a book of any enchantment outright, paid in XP points (your total experience, not your levels).
- **Crates and envoys** - Lost books drop from both. A lost book cleans off when you right-click it and turns into a real book of its tier.
- **Blacksmith** - two books of the same enchantment and level can be fused into a higher level.

## Applying a book

Drag the book onto the item and drop it. The book rolls its success rate:

- **Success** - the enchantment is added to the item.
- **Failure** - the book is used up, and the destroy rate decides whether the item survives.

An item holds **9 custom enchantments**. A Slot Crystal adds one more slot to an item. `/ce limit` tells you how many the item in your hand has and how many are left.

## Scrolls and dusts

| Item | What it does |
|---|---|
| **White Scroll** | Marks an item PROTECTED. The next destroy rate that would break it is spent instead, and the item survives. One scroll, one save. |
| **Black Scroll** | Removes a random custom enchantment from the item. Vanilla enchantments are untouched. |
| **Transmog Scroll** | Sorts the item's lore and adds its enchantment count to the end of the name. |
| **Magical Angel Dust** | Raises a book's success rate by 2-30%. |
| **Magical Fixing Dust** | Lowers a book's destroy rate by 2-10%. |
| **Mystery Dust** | Turns into a random dust when opened. |
| **The Grand Scrambler** | Re-rolls a book's success and destroy rates. |

Scrolls and dusts come from crates and envoys, and the Black and White Scrolls can be bought in the [Special Shop](Special-Shop-Enchanting.md).

## Commands

`/ce` also works as `/crazyenchantments` and `/enchanter`.

| Command | What it does |
|---|---|
| `/ce` | Opens the Crazy Enchanter shop |
| `/ce help` | Shows the command list |
| `/ce tinker` | Opens the Tinkerer, which recycles enchanted items and books into XP bottles |
| `/ce blacksmith` | Opens the Blacksmith, where books and items are combined |
| `/ce limit` | Shows the enchantment limit for the item in your hand |
| `/ce procnotify` | Toggles messages when your enchantments trigger |

### Blacksmith

| You put in | You get | Cost |
|---|---|---|
| Two books of the same enchantment and level | One book of that enchantment, one level higher | 5 XP levels |
| Two enchanted items | One item carrying both sets of enchantments | 3 XP levels |

### Tinkerer

Drop enchanted items or books into the Tinkerer and accept the trade to get **Recycled XP** bottles back. The bottles are worth the enchantments you gave up, so the Tinkerer is how you turn a bad book into experience instead of throwing it away. The item is consumed.

## Good to know

- Every enchantment states where it works - main hand, one armour slot, or every worn piece - in its description. Copies of the same enchantment on one item do not stack unless the description says they do.
- Custom enchantments and vanilla enchantments are separate. Black Scrolls, the enchant limit and the tier tables only concern the custom ones.
