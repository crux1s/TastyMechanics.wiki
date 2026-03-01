<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Wheel Campaigns</h1>
<p>A wheel campaign is a continuous period of share ownership for a single ticker, during which options are sold against the position. TastyMechanics automatically detects and tracks these campaigns from your CSV.</p>
<hr>
<h2>How campaigns are detected</h2>
<p>A campaign starts when you buy <strong>100 or more shares</strong> of a ticker (controlled by <code>WHEEL_MIN_SHARES = 100</code> in <code>config.py</code>). It ends when your share count reaches zero via a sale or assignment.</p>
<p>If you exit and re-enter the same ticker, each ownership period becomes a separate campaign. Multiple campaigns per ticker are supported.</p>
<hr>
<h2>Effective basis</h2>
<p>Effective basis is your true cost per share after accounting for all premiums collected:</p>
<pre><code>Effective Basis = (Total Share Cost − Campaign Premiums − Dividends) ÷ Shares Held
</code></pre>
<p>A lower effective basis than your purchase price means your option selling has already reduced your break-even point.</p>
<hr>
<h2>Realized P&amp;L (open campaigns)</h2>
<p>For open campaigns (shares still held):</p>
<pre><code>Realized P&amp;L = Campaign Premiums + Dividends
</code></pre>
<p>Share unrealised gain/loss is not included — only cash actually banked.</p>
<p>For closed campaigns (shares sold):</p>
<pre><code>Realized P&amp;L = Premiums + Dividends + Share Exit Proceeds − Share Cost
</code></pre>
<hr>
<h2>Pre-campaign options</h2>
<p>Options sold <strong>before</strong> your first share purchase on a ticker are classified as standalone P&amp;L, not campaign premiums. This prevents pre-purchase speculation from inflating your effective basis calculation.</p>
<p>Example: if you sold a put on SMR in October, got assigned in January, and then sold covered calls — only the post-assignment covered calls count as campaign premiums. The October put P&amp;L is standalone.</p>
<hr>
<h2>House Money mode</h2>
<p>The <strong>Lifetime "House Money"</strong> toggle sits in the <strong>Wheel Campaigns tab header</strong> (right side of the heading row). It changes how multiple campaigns on the same ticker are combined.</p>

Mode | Behaviour
-- | --
OFF (default) | Each campaign is independent. Basis resets to zero on re-entry.
ON | All campaigns for a ticker are combined. Premiums from previous campaigns reduce the basis of the current one.


<hr>
<h2>Option roll chains</h2>
<p>Within each campaign card, calls and puts are tracked as separate chains. A new chain starts when there is a gap of more than a configurable number of days between the close of one position and the open of the next on the same option type.</p>
<p>This lets you visualise your roll history — how many times you rolled a put down, or extended a covered call out in time.</p></body></html><!--EndFragment-->
</body>
</html>