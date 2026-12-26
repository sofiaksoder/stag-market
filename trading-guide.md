# Trading guide

### The Trade tab

| Panel | What it shows |
| ----- | ------------- |
| **Header** | Last price and change for `STAG`. `IN SYNC` means your book matches the exchange's sequence numbers. `seq` is the latest message number and `msg/s` is feed rate. |
| **Order book** | Resting orders by price. Asks (sellers, red) are above the spread, bids (buyers, green) below. Sizes are in shares. The `MINE` columns show your own resting quantity at that price. |
| **Spread row** | `spread` = best ask − best bid. The bold number is the last trade price. `mid` is the midpoint of best bid and best ask. |
| **Chart** | 3-second candles (open, high, low, close) with volume bars underneath. |
| **Order ticket** | Where you place orders (account `SIM-01`). |
| **Open orders / Fills / Session log** | Your resting orders, your executions, and a log of events. |
| **Trades** | Every trade on the exchange. A dot marks trades that are yours. |

### Placing an order

1. Pick **Buy** or **Sell**.
2. Pick **Limit** or **Market**.
3. For a limit order, set the **Limit Price** with the `−` / `+` buttons or by typing. It starts at the mid price.
4. Set the **Quantity**, or use the 100 / 500 / 1,000 presets. Orders over 50,000 shares are rejected.
5. Check **Est. Notional** (price × quantity), then click the submit button, which reads like `Buy 100 @ 142.57`.

You can also click a price in the order book to fill the price in.

### Limit vs. market

**Limit:** trade at your price or better.
- If it crosses the spread (a buy at or above the best ask, or a sell at or below the best bid), it fills immediately.
- Otherwise it rests in the book. It appears under **Open Orders**, and your quantity shows in the `MINE` column at that price.

**Market:** trade immediately at the best available prices. You are guaranteed a fill (if there is liquidity) but not a price.

### Example

Book: best bid **142.54**, best ask **142.60**, spread **0.06**.

| Order | Result |
| ----- | ------ |
| Buy limit 100 @ **142.57** | Sits between the bid and ask. Rests as the new best bid. Fills only if a seller comes down to 142.57. |
| Buy limit 100 @ **142.60** | Matches the best ask immediately. |
| Buy limit 100 @ **142.40** | Rests below the best bid, far from the action. |
| Buy market 500 | Takes the best asks first (200 @ 142.60, 200 @ 142.61, then 100 @ 142.62), so your average price is above 142.60. |

### Reading your results (Portfolio tab)

| Field | Meaning |
| ----- | ------- |
| **Position** | Shares held. Positive is long, negative is short. |
| **Avg Price** | Average cost of your open position. |
| **Mark** | Last trade price, used to value your position. |
| **Unrealized** | Paper profit or loss on the open position: (Mark − Avg Price) × position. |
| **Realized** | Profit or loss locked in by closing positions. |
| **Net P&L** | Realized + Unrealized. Charted every 1.2 s. |

**Fill History** lists each execution (price, quantity, side, role, time). P&L uses average cost, marked to the last trade.

### Tips for newcomers

1. **Look at the spread first.** A market buy pays at least the best ask, so you give up half the spread or more immediately.
2. **Use limit orders by default.** Resting a bid at or just above the best bid costs nothing but patience.
3. **Check depth before sizing up.** If each level holds 200 shares, a 1,000-share market order walks five levels.
4. **Time priority matters.** At the same price, the earliest order fills first. Place early and don't re-price unnecessarily.
5. **Don't chase.** Fills at the edge of a fast move often reverse. Watch the candles and the Trades panel.
6. **Watch `Unrealized`.** It changes with every trade, but it only becomes real when you close the position.
7. **Check `IN SYNC`.** If it's not green, don't trust the book.
8. **Start with 100 shares** until you understand how fills and P&L behave.

### Stag-style trade

The project is named after *stagging*: buying at the open and selling quickly for a small gain.

1. Buy with a limit order near the best bid.
2. After it fills, place a sell limit a few ticks above your **Avg Price**.
3. If the market moves against you, cancel and exit rather than hoping.

One tick is $0.01, so a trade needs to clear the spread to be profitable. A two-tick spread requires more than two ticks of movement.

### Replay and Performance tabs

- **Replay** steps through a recorded session (`seed 42`) using the journal. Use `|◀`, `−1`, `▶ Play`, `+1`, `▶|`, and the 1× / 4× / 16× speed buttons. The book is rebuilt from the journal at each point, and the same journal always produces the same result.
- **Performance** shows benchmark results: latency histograms for add, match, and cancel, the wire-to-wire breakdown, and the optimization log.
