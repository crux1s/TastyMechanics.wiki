# Closed Trades

The closed trades table pairs every opening transaction (Sell to Open) with its matching closing transaction (Buy to Close, Expiration, or Assignment) and computes per-trade metrics.

---

## How trades are paired

Multi-leg trades (strangles, iron condors, spreads) are grouped by **order ID** using a Union-Find algorithm. All legs that share an order ID, or share a ticker and are placed within a short time window of each other, are treated as a single trade.

Each group is then matched:
- **Sell to Open** rows establish the opening credit
- **Buy to Close**, **Expiration**, or **Assignment** rows close the position
- The net cash flow across all legs = Net P&L

---

## Columns

| Column | Description |
|---|---|
| Ticker | Underlying symbol |
| Trade Type | Strategy classification (see below) |
| Open Date | Date of the first STO leg |
| Close Date | Date of the final closing leg |
| Days Held | Calendar days from open to close |
| DTE Open | Days to expiry at time of opening |
| Premium Rcvd | Total credit received (negative for debit trades) |
| Net P/L | Premium received minus buyback cost |
| Capture % | Net P&L ÷ Premium Received × 100 |
| Ann Return % | Net P&L ÷ Capital Risk × 365 ÷ Days Held × 100 (capped at ±500%) |
| Prem/Day | Premium Received ÷ Days Held |
| Capital Risk | Maximum potential loss (see below) |
| Close Type | How the position was closed |
| Won | True if Net P&L > 0 |
| Is Credit | True if Premium Received > 0 |

---

## Capital Risk calculation

Capital Risk is used to compute Ann Return % and gives context for position sizing.

| Strategy | Capital Risk |
|---|---|
| Short Put | Strike × 100 |
| Short Call (covered) | Share cost basis |
| Spread (defined risk) | Width of spread × 100 − credit received |
| Index options (SPX, XSP etc.) | Premium received (cash-secured not applicable) |
| Iron Condor | Width of wider spread × 100 |

> **Known limitation:** Index options are currently identified by strike price > 500. This will misclassify high-priced equities (MSTR, NFLX, AVGO) as indexes. A fix using an explicit `KNOWN_INDEXES` list is planned.

---

## Close types

| Icon | Type | Meaning |
|---|---|---|
| ✂️ Closed | Manual close | Bought back before expiry |
| ⏹️ Expired | Expiration | Expired worthless (full capture) |
| 📋 Assigned | Assignment | Option exercised — shares delivered |

---

## Strategy classification

Trades are classified based on the combination of option types in the group:

| Strategy | Legs |
|---|---|
| Short Put | 1 put, STO |
| Short Call | 1 call, STO |
| Short Strangle | 1 put + 1 call, same expiry |
| Iron Condor | 2 puts + 2 calls, defined risk |
| Put Credit Spread | 2 puts, defined risk |
| Call Credit Spread | 2 calls, defined risk |
| Calendar Spread | Same strike, different expiries |
| Call Butterfly | 3 calls |
| Short Put (x2) | 2 puts, same strike, same expiry |
| Call Debit Spread | 2 calls, net debit |

---

## Capture %

Capture % measures how much of the opening premium was kept:

- **100%** — expired worthless, full premium captured
- **50%** — bought back at half the opening credit (TastyTrade's recommended management target)
- **0%** — bought back at exactly the opening credit, breakeven
- **Negative** — bought back for more than the opening credit, a loss

Debit trades (calendars, butterflies, debit spreads) will show negative premium and negative or positive capture depending on outcome.
