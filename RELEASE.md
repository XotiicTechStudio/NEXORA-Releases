NEXORA 2.0.0
NEXORA 2.0 brings together Phases 1–10 of the 2.0 blueprint. Everything from 1.4.2 is still here: the bots, the ledgers, the history and the settings are untouched.
New in 2.0
Markets and scanner (Phase 2). 6 markets, 65+ instruments and a scanner with technical indicators. Discord trade notifications go to a webhook and to bot DMs.
Strategy library (Phase 3). 21 strategy families and a Strategy Lab with agent filters.
Competition (Phase 4). Bots compete on the same days and the same costs, with a scoreboard.
Agents (Phase 5). Agents have a fixed list of tools. Nothing that touches money is on any agent's list.
Advanced risk (Phase 6). Freeze and unfreeze, risk alerts, and a risk events log.
Screens (Phase 7). Command center, learning, reports and memory.
ML lab (Phase 8). Logistic, forest, ridge and k-means models in plain Python, tested walk-forward. Model output is advice only and never places an order.
Strategy pipeline and audit log (Phase 9).
New settings go through backtest, validation on days the search never saw, and competition on sealed days.
The owner then approves, rejects, retires or rolls back.
Every POST and every safety step goes to an append-only, hash-chained audit log.
Phase 10: real money
Graduation. A bot may trade real money only after its own forward record passes the fixed research gates:
at least 60 sessions and 100 closed trades in PAPER or LIVE on SPY;
still positive with every fee paid twice;
a drawdown inside the budget;
a block-bootstrap lower bound above zero;
no incidents.
Replays, shadow sessions and backtests never count. Each version (strategy plus exact settings) is judged on its own record, so new settings start from zero.
Manual live (typing ARM LIVE) follows the same rule. It trades only graduated versions, with the settings that earned the record. If no bot has graduated, it refuses.
Hands-off. The owner switches it on once by typing TRADE REAL MONEY and setting:
a daily cap;
a daily loss limit;
a weekly loss limit.
On each market day it starts a LIVE session one minute after the open, but only if every check passes. There are no new starts in the last 30 minutes. The LIVE gate expires at the close.
Trips. Hitting the daily or weekly loss limit, or pressing the kill switch, does three things:
runs the kill switch (cancels open orders, sells, disarms);
switches hands-off off, and it stays off until the owner switches it on again;
sends an alert to Discord DMs.
Every enable, start, refusal and trip is written to the audit log.
The Real money screen shows:
each bot's progress towards graduation, and what it still needs;
the hands-off switch and its limits;
what is blocking a start right now;
today's and this week's live results.
Proofs in tests.
Every POST route is sent a hostile body, and none of them arms real money. The one exception is the owner's own live start with the exact phrase.
Only the desk arms the live gate.
The agents, models, pipeline, scanner, competition, Discord and Scout modules cannot reach live trading.
A restart never comes back armed.
Real money can be lost. A passing paper record is a screening threshold, not a promise of future profit.


1. Get 2.0 running. Your old 1.4.2 is still open, so 2.0 isn't installed yet. I can close the old one, back up your data, install 2.0 and open it (question at the end).

2. Leave NEXORA open on market days. Your settings already have Auto paper on, with Alpaca prices and a $50 paper budget. Each market day it:

starts paper trading by itself at the open (6:30 AM your time);
sells everything before the close (1:00 PM);
rolls over to the next day.

Your PC has to be on and awake, with NEXORA open, during those hours. These are paper trades only: no real money.

3. Let the bots build their records. Here's where your real paper results stand (Dec 15–18):

Bot	Paper days	Trades	Net
Orbit (trend)	4 of 60	7 of 100	+$0.08
Blaze (breakout)	2 of 60	2 of 100	+$0.01
Vega (ORB)	1 of 60	1 of 100	+$0.05
Echo (mean reversion)	0	0	—
Each bot needs at least 60 trading days, which is about 3 months.
They trade only 1–2 times a day, so reaching 100 trades may take longer than 3 months.
A bot also has to stay profitable with fees counted twice to graduate. Some never will, and that's the system protecting your money.
Check progress on the Real money screen.
Don't change a bot's settings in the Strategy pipeline unless you mean to: its record starts over from zero.

4. When at least one bot shows "Graduated":

In Broker setup, save your Live Alpaca keys. These come from your live Alpaca account and are separate from the paper keys.
On the Real money screen, set your daily cap and your daily and weekly loss limits.
Type TRADE REAL MONEY and press Switch hands-off on.

From then on it trades real money by itself each market day, using graduated bots only. If a loss limit is hit, it stops and DMs you on Discord. The Kill switch in the top bar stops everything instantly.
