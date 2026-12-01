# Auction House

The Auction House lets you sell items to other players at your own price. It comes from the **AuctionHouse** plugin, and everyone can use it.

## Commands

| Command | What it does |
|---|---|
| `/ah` | Open the Auction House and browse listings |
| `/ah sell <price>` | List the item in your hand at a fixed "buy it now" price |
| `/ah bid <price>` | List the item in your hand as an auction with a starting bid |
| `/ah announce` | Toggle announcements when someone lists an item |

## The rules

| | Buy it now | Bid auction |
|---|---|---|
| Lasts | 48 hours | 4 hours |
| Minimum price | $100 | $100 |
| Maximum price | none | $100,000,000 |

- **Tax:** 10% is taken from the sale price.
- **Limit:** you can have up to 10 auctions at once.
- **Setup:** a listing takes 5 seconds to go up.
- **Bids:** each bid must beat the last by at least 10%. A bid placed in the final minute extends the auction to one minute.
- **Whole stacks only:** you can't buy part of a listing.
- **Payment:** when your item sells, the money is paid to you straight away.
