# Wheel Campaigns

A wheel campaign is a continuous period of share ownership for a single ticker, during which options are sold against the position. TastyMechanics automatically detects and tracks these campaigns from your CSV.

---

## How campaigns are detected

A campaign starts when you buy **100 or more shares** of a ticker (controlled by `WHEEL_MIN_SHARES = 100` in `config.py`). It ends when your share count reaches zero via a sale or assignment.

If you exit and re-enter the same ticker, each ownership period becomes a separate campaign. Multiple campaigns per ticker are supported.

---

## Effective basis

Effective basis is your true cost per share after accounting for all premiums collected:

```
Effective Basis = (Total Share Cost − Campaign Premiums − Dividends) ÷ Shares Held
```

A lower effective basis than your purchase price means your option selling has already reduced your break-even point.

---

## Realized P&L (open campaigns)

For open campaigns (shares still held):

```
Realized P&L = Campaign Premiums + Dividends
```

Share unrealised gain/loss is not included — only cash actually banked.

For closed campaigns (shares sold):

```
Realized P&L = Premiums + Dividends + Share Exit Proceeds − Share Cost
```

---

## Pre-campaign options

Options sold **before** your first share purchase on a ticker are classified as standalone P&L, not campaign premiums. This prevents pre-purchase speculation from inflating your effective basis calculation.

Example: if you sold a put on SMR in October, got assigned in January, and then sold covered calls — only the post-assignment covered calls count as campaign premiums. The October put P&L is standalone.

---

## House Money mode

The **Lifetime "House Money"** toggle in the sidebar changes how multiple campaigns on the same ticker are combined.

| Mode | Behaviour |
|---|---|
| OFF (default) | Each campaign is independent. Basis resets to zero on re-entry. |
| ON | All campaigns for a ticker are combined. Premiums from previous campaigns reduce the basis of the current one. |

House Money mode is useful if you exited and re-entered a ticker and want to see your true all-time effective basis across the full history.

---

## Campaign card

Each open campaign shows:

| Field | Description |
|---|---|
| Entry Basis | Average cost per share paid |
| Effective Basis | Entry basis minus premiums and dividends collected |
| Premiums Banked | Total option premium received during this campaign |
| Dividends | Dividends received during this campaign |
| Realised P&L | Cash actually banked — premiums + dividends |
| Capital Deployed | Current market value of share position (shares × entry basis) |

---

## Option roll chains

Within each campaign card, calls and puts are tracked as separate chains. A new chain starts when there is a gap of more than a configurable number of days between the close of one position and the open of the next on the same option type.

This lets you visualise your roll history — how many times you rolled a put down, or extended a covered call out in time.
