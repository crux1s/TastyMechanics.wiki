<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Test Suite</h1>
<p><code>test_tastymechanics.py</code> contains 294 tests across 24 sections. Tests run directly against real CSV data with no Streamlit server required.</p>
<hr>
<h2>Running the tests</h2>
<pre><code class="language-bash">python test_tastymechanics.py
</code></pre>
<p>Place your TastyTrade CSV (named <code>tastytrade_*.csv</code> or <code>tastymechanics_*.csv</code>) in the same folder as the script. The suite will find it automatically.</p>
<p>A passing run looks like:</p>
<pre><code>GRAND TOTAL:  294 tests  |  294 passed  |  0 failed
All tests passed ✅
</code></pre>
<p>A failing run exits with code 1 and prints every failed test with the actual vs expected value.</p>
<hr>
<h2>What is tested</h2>

Section | Coverage
-- | --
1. Data loading | Row counts, column types, date parsing
2. FIFO equity P&L | Per-ticker realised gains, fractional shares, lot matching
3. Options cash flows | Total options P&L, SPX settlement, futures
4. Dividends & interest | Income component totals
5. Campaign accounting | Pre vs post-purchase option attribution
6. Total realised P&L | All three components summed correctly
7. Portfolio stats | Deposits, withdrawals, ROR, cash balance
8. Open equity positions | Share counts, cost basis, blended basis
9. Windowed P&L (All Time) | Consistency check against ground truth
10. Edge cases | Assignments, expirations, cash-settled index, transfers
11. Campaign cards | Per-ticker premiums, effective basis, campaign P&L
12. Outside-window options | Pre-purchase standalone option P&L
13. Named window P&L | 7d, 30d, 90d, YTD, All Time values
14. Capital deployed | Per-ticker and total capital in shares
15. Ticker-level options P&L | RKLB, INTC, XYZ, GLD, SPX, futures
16. Self-calibrating invariants | Structural checks that work on any CSV
17. Closed trades — core | Total count, win rate, P&L, per-ticker, spot trades
18. Closed trades — strategy | Count and P&L per strategy type
19. Closed trades — close types | Expired/assigned/closed counts, debit trades
20. Closed trades — windows | YTD/7d/30d filtering, boundary checks
21. Union-Find helpers | _uf_find, _uf_union, _group_symbols_by_order
22. calc_dte | DTE calculation, edge cases, non-option rows
23. build_option_chains | Chain detection, rolls, multi-type, empty input
24. UI helpers | xe() HTML escaping, identify_pos_type(), detect_strategy()


<hr>
<h2>VERIFIED tests</h2>
<p>Four tests are marked <strong>VERIFIED</strong> — the exact values were cross-checked screenshot-by-screenshot against the live TastyTrade transaction history UI:</p>
<ul>
<li><strong>SLV Put</strong> — Jan 7 → Jan 10 2026, credit $100.88, net P&amp;L $39.76</li>
<li><strong>INTC Losing Put</strong> — Jan 28 → Feb 17 2026, credit $103.88, net P&amp;L -$13.24</li>
<li><strong>SMR Losing Put</strong> — Jan 26 → Feb 17 2026, credit $60.88, net P&amp;L -$87.24</li>
<li><strong>TSLA Call Debit Spread</strong> — Oct 2 BTO 457.5C/$12.23 + STO 460C/$10.93, both expired worthless Oct 4. Net -$132.24, Capture % = None (not -100%)</li>
</ul>
<p>These tests confirm trade pairing logic, debit trade display, and that Capture % is correctly suppressed for non-credit trades.</p>
<hr>
<h2>Section 24 — UI helpers</h2>
<p>Three functions tested in Section 24:</p>
<p><strong><code>xe(value)</code></strong> — HTML-escapes strings passed into rendered HTML. Tests confirm <code>&lt;</code>, <code>&gt;</code>, <code>&amp;</code>, <code>"</code> are all escaped correctly, non-string types pass through unchanged, and <code>None</code> returns <code>None</code>.</p>
<p><strong><code>identify_pos_type(row)</code></strong> — classifies a position row as Long/Short Stock, Long/Short Call, Long/Short Put, Future Option Short Put, or Asset. Tests cover all branches including unknown instrument types.</p>
<p><strong><code>detect_strategy(df)</code></strong> — classifies a group of legs into a strategy name. Tests cover: Short Put, Covered Call, Covered Strangle, Short Strangle, Jade Lizard, Big Lizard, Risk Reversal, Call Butterfly, Put Butterfly, Calendar Spread, Call Debit Spread, Long Call, Long Stock, and Custom/Mixed fallback.</p>
<p>Two bugs were found and fixed during this section:</p>
<ul>
<li><strong>Call Butterfly false positive</strong> — was incorrectly matching Call Debit Spread when <code>lc==2, sc==1</code> with 3 strikes. Fixed by verifying the short call is the middle strike.</li>
<li><strong>Long Call false positive</strong> — <code>lc&gt;0</code> matched groups with 2+ unmatched long calls. Fixed to <code>lc==1</code>.</li>
</ul>
<hr>
<h2>Updating tests after a new CSV export</h2>
<p>When you export a fresh CSV with new trades, some aggregate tests will fail because the snapshot values have changed. To update:</p>
<ol>
<li>Run the tests and note which fail</li>
<li>The failures will be aggregate counts and totals (row count, total P&amp;L, window P&amp;L etc.)</li>
<li>Update the expected values in the relevant <code>check()</code> calls</li>
<li>The <strong>VERIFIED</strong> tests and <strong>invariant</strong> tests (section 16) will not need updating — they are structural</li>
</ol>
<hr>
<h2>Self-calibrating invariants (section 16)</h2>
<p>Section 16 contains tests that are valid for <strong>any</strong> CSV — they check structural correctness rather than specific values:</p>
<ul>
<li>All expiration rows sum to $0</li>
<li>All assignment option rows sum to $0</li>
<li>All equity buy rows have positive Net_Qty_Row</li>
<li>All equity sell rows have negative Net_Qty_Row</li>
<li>FIFO equity P&amp;L is less than or equal to gross sale proceeds</li>
<li>All Time window P&amp;L equals the sum of components</li>
<li>Net deposited is &gt;= 0</li>
<li>Total capital deployed is &gt; 0</li>
</ul>
<p>These never need updating and will catch structural bugs on any account's CSV.</p>
<hr>
<h2>Adding new tests</h2>
<p>When adding a new feature or fixing a bug, add tests at the same time:</p>
<ol>
<li>Find the real values from your CSV using a quick Python snippet</li>
<li>Add <code>check()</code> or <code>check_int()</code> calls in the appropriate section</li>
<li>If you manually verified a value against the TastyTrade UI, prefix the test name with <code>VERIFIED</code></li>
<li>Run the full suite to confirm all 294 (+ your new ones) pass</li>
</ol></body></html><!--EndFragment-->
</body>
</html>