# Architecture

TastyMechanics is split into focused modules with a strict one-way dependency chain. No module imports from the one above it in the chain.

---

## Module structure

```
config.py          Constants only — OPT_TYPES, TRADE_TYPES, thresholds, patterns
models.py          Dataclasses — Campaign, AppData, ParsedData
ingestion.py       CSV parsing — pure Python, no Streamlit dependency
mechanics.py       Analytics engine — FIFO, campaigns, trade classification
ui_components.py   Visual helpers — formatters, colour functions, chart builders
tastymechanics.py  Streamlit wiring — sidebar, tabs, cached wrappers, rendering
```

**Dependency direction (one way only):**
```
tastymechanics.py
    └── ui_components.py
    └── mechanics.py
            └── ingestion.py
                    └── models.py
                            └── config.py
```

---

## Data flow

```
CSV upload (bytes)
  └── load_and_parse(file_bytes)          @st.cache_data(max_entries=2)
        └── parse_csv() → ParsedData      ingestion.py
              └── compute_app_data()      mechanics.py → AppData
                    └── window slices     recomputed on selector change (fast, uncached)
```

---

## Key design decisions

### Pure analytics layer
`mechanics.py` has zero Streamlit imports. Every function is independently importable and testable without a running server. This is what makes the test suite possible.

### Thin cache wrappers
`@st.cache_data` lives only in `tastymechanics.py`. DataFrame and `ParsedData` parameters are prefixed with `_` to skip hashing — hashing a large DataFrame on every rerun is more expensive than running the math cold. Only small scalar arguments like `use_lifetime: bool` are hashed.

### main() entry point
All rendering code runs inside `main()` so figure objects, intermediate DataFrames, and local variables are freed when the function returns, rather than persisting as module globals for the lifetime of the server process.

### Naive UTC everywhere
TastyTrade exports UTC timestamps. These are parsed as UTC then immediately stripped to naive (no timezone). No conversion to US/Eastern is performed. All dates are consistently offset by the same amount — calculations are unaffected, and DST complexity is avoided entirely.

### Single FIFO engine
`_iter_fifo_sells()` in `mechanics.py` is the sole source of truth for equity cost basis. It maintains a separate deque per ticker and yields `(date, proceeds, cost_basis)` tuples. Callers apply their own window filtering and bucketing.

### AppData dataclass
`compute_app_data()` returns a typed `AppData` dataclass, not a positional tuple. Fields are named and self-documenting. Safe to extend without breaking callers.

### Union-Find trade grouping
Multi-leg option trades are grouped using a Union-Find (disjoint set) algorithm on order IDs. Legs sharing an order ID are unioned into one group. This correctly handles iron condors, strangles, and spreads placed as a single order, regardless of how many individual rows TastyTrade generates.

### LEAPS separation
Trades with DTE > 90 at open are excluded from ThetaGang short-premium metrics and surfaced as a separate callout. This prevents long-dated positions from distorting win rate, capture %, and management rate statistics.

---

## Adding a new metric

1. Add the calculation to `mechanics.py` — keep it pure Python, no Streamlit
2. Add the result to the `AppData` dataclass in `models.py` if it needs to be passed to the UI
3. Add rendering in the appropriate `render_tabN()` function in `tastymechanics.py`
4. Add tests to `test_tastymechanics.py` using real CSV values

---

## Adding a new config constant

Add to `config.py` only. Import in `mechanics.py` or `ingestion.py` as needed. Never hardcode thresholds inline — all tunable values belong in `config.py`.
