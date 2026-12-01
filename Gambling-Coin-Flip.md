# Coin Flip

Use `/cf` or `/coinflip` to open **UltraCoinFlip**. Both players put up the same amount from their in-game balance. One side wins the toss; the loser gets nothing back.

## Start, join or cancel

1. **Start:** choose Create in the menu or run `/cf create <amount>` (for example, `/cf create 1000`). Pick heads or tails and confirm your bet.
2. **Join:** select another player's game in `/cf` and confirm the stake. You take the opposite side and match their bet.
3. **Cancel:** run `/cf delete` before someone joins to get your stake back. Once the toss starts, closing the menu or disconnecting doesn't cancel it.

You can host one game at a time. The minimum bet is **$100**, with no fixed maximum beyond what you can afford. If you disconnect while waiting for an opponent, your game is cancelled and the refund is applied when you reconnect.

## Payout

The winner gets the combined pot minus a **10% tax**. If you each bet $1,000, the winner receives $1,800 ($800 profit), and the loser is down $1,000.

## Other commands

| Command | What it does |
|---|---|
| `/cf private` | Toggle invite-only mode for your game |
| `/cf invite <player>` | Invite a player to your game |
| `/cf uninvite <player>` | Remove a player's invite |
| `/cf accept [id]` / `/cf deny [id]` | Respond to an invite; use its ID if you have several |
| `/cf history` | View your past games |
| `/cf stats [player]` | View your stats or another player's |
| `/cf leaderboard` | Browse the leaderboards |
| `/cf settings` | Open personal settings |
