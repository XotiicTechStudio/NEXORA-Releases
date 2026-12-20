# NEXORA 2.0.0 — The Next Generation of Automated Trading

**A complete evolution of NEXORA. Ten development phases. Six markets. 21 strategy families. Advanced AI-assisted research, competition, risk management, and a controlled path to live trading.**

NEXORA 2.0 brings together all ten phases of the 2.0 blueprint, transforming the platform into a comprehensive trading research and execution system.

Everything from **NEXORA 1.4.2 remains intact**. Your existing bots, ledgers, trading history, data, and settings are preserved. This is an expansion of your existing application, not a replacement.

---

# What's New in 2.0

### Phase 2 — Markets & Intelligent Scanner
- Six supported markets.
- More than 65 instruments.
- Technical-indicator-powered market scanner.
- Discord trade notifications through webhooks and individual bot DMs.

### Phase 3 — Strategy Library
- 21 strategy families.
- Dedicated Strategy Lab.
- Agent-based strategy filtering.
- Expanded strategy research and comparison capabilities.

### Phase 4 — Bot Competition
Bots now compete under identical conditions:
- Same trading days.
- Same starting conditions.
- Same transaction costs.
- Centralized performance scoreboard.

This makes performance comparisons fair and measurable.

### Phase 5 — Autonomous Research Agents
Dedicated agents can research, analyze, evaluate, and assist with trading decisions.

Every agent operates with a fixed, restricted toolset. **No agent has access to anything that can directly move money or execute live trades.**

### Phase 6 — Advanced Risk Management
- Freeze and unfreeze controls.
- Automated risk alerts.
- Centralized risk-event logging.
- Additional safeguards against uncontrolled trading.

### Phase 7 — Expanded Command Center
A redesigned operational experience featuring:
- Trading Command Center.
- Learning dashboard.
- Performance reports.
- Bot memory and historical insights.

### Phase 8 — Machine Learning Laboratory
Four built-in machine-learning approaches:
- Logistic Regression.
- Random Forest.
- Ridge Regression.
- K-Means Clustering.

Models are implemented in plain Python and evaluated using walk-forward testing.

**ML predictions are advisory only. They cannot place orders or independently activate trading.**

### Phase 9 — Strategy Pipeline & Audit System
Every new strategy configuration follows a controlled research pipeline:

1. Backtesting.
2. Independent validation using previously unseen days.
3. Competition using sealed evaluation days.
4. Owner review and approval.

The owner can approve, reject, retire, or roll back strategy versions.

Every POST request and safety-critical action is recorded in an append-only, hash-chained audit log.

---

# Phase 10 — Real-Money Trading

The biggest addition to NEXORA 2.0 is a carefully restricted pathway from paper trading to live trading.

Real-money trading is not automatically available to every bot. Each individual bot must prove its performance before becoming eligible.

### 1. Bot Graduation System

A bot must independently satisfy every research requirement:

| Requirement | Graduation threshold |
|---|---|
| Trading sessions | At least 60 |
| Closed trades | At least 100 |
| Market | SPY |
| Trading environment | PAPER or LIVE |
| Fee-adjusted performance | Positive with fees counted twice |
| Drawdown | Within its assigned risk budget |
| Statistical confidence | Block-bootstrap lower bound above zero |
| Safety incidents | Zero |

Backtests, replays, and shadow sessions do not count toward graduation.

Each strategy version is evaluated independently. A strategy includes its exact settings, meaning changing its configuration resets its graduation record.

**No shortcuts. No borrowed performance records. No exceptions.**

### 2. Manual Live Trading

The owner can manually activate live trading by entering:

`ARM LIVE`

However, manual activation does not bypass graduation.

Only bots with approved graduation records can trade live, and they must use the exact settings that earned their qualification.

If no bot has graduated, NEXORA refuses to activate live trading.

### 3. Hands-Off Automated Trading

Once a bot has graduated, the owner can enable hands-off live trading.

The owner must explicitly enter:

`TRADE REAL MONEY`

Then configure:

- Daily spending cap.
- Daily maximum loss.
- Weekly maximum loss.

Once activated, NEXORA can automatically start live sessions on market days.

**Automated session rules:**
- Starts one minute after the market opens.
- Only starts when every safety check passes.
- No new sessions during the final 30 minutes of the trading day.
- Live authorization expires at market close.
- Only graduated strategy versions are eligible.

The owner does not need to manually start every trading session, but all configured restrictions remain active.

### 4. Emergency Protection & Automatic Shutdown

If a daily or weekly loss limit is reached, or the owner activates the kill switch, NEXORA immediately initiates its shutdown procedure:

1. Cancel outstanding orders.
2. Attempt to close open positions.
3. Disarm live trading.
4. Disable hands-off mode.
5. Send an emergency Discord DM.

Hands-off mode stays disabled until the owner explicitly enables it again.

Every activation, attempted start, refusal, and emergency shutdown is written to the audit log.

*Note: Market closures, broker outages, rejected orders, and execution delays can affect how quickly positions are closed. The kill switch cannot guarantee that every position is immediately liquidated.*

### 5. Real-Money Command Center

The new Real Money screen provides a centralized view of live-trading eligibility and performance.

It displays:
- Every bot's graduation progress.
- Remaining sessions and trades required.
- Outstanding graduation requirements.
- Hands-off trading status.
- Daily and weekly risk limits.
- Current reasons preventing a live session.
- Today's live trading performance.
- Weekly live trading performance.

Everything needed to monitor and control live trading is available in one place.

### 6. Security & Verification

NEXORA 2.0 includes dedicated safety tests covering the entire live-trading authorization system.

- Every POST endpoint is tested with hostile request bodies.
- Unauthenticated and unauthorized requests cannot arm live trading.
- Only the owner's authorized live-start procedure can activate the live gate.
- Agents cannot access live-trading execution.
- ML models cannot access live-trading execution.
- The strategy pipeline cannot access live-trading execution.
- The scanner, competition, Discord, and Scout modules cannot access live-trading execution.
- Restarting NEXORA never restores an armed live-trading state.

**Only the authorized trading desk can activate the live gate.**

---

# Important: Real Money & Risk

Live trading involves real financial risk. You can lose money, including more than expected during volatile conditions or execution failures.

Passing NEXORA's graduation requirements does not guarantee future profitability. Historical performance is not a promise of future results.

The graduation system is a research and risk-screening mechanism, not a guarantee that a strategy will make money.

---

# Getting Started With NEXORA 2.0

## Step 1 — Install the Update

Your existing NEXORA 1.4.2 installation is still running.

Before using 2.0:
1. Close NEXORA 1.4.2.
2. Back up your existing data.
3. Install NEXORA 2.0.0.
4. Launch the new version.
5. Verify that your bots, history, ledgers, and settings have carried over correctly.

Your existing data should remain untouched.

## Step 2 — Keep NEXORA Running

Your current configuration already has:
- Automatic paper trading enabled.
- Alpaca market data.
- A $50 paper-trading budget.

On each market day, NEXORA automatically:

| Time (your local time) | Action |
|---|---|
| 6:30 AM | Starts paper trading |
| Before 1:00 PM | Closes positions |
| After close | Rolls over to the next trading day |

**Important:** Your PC must remain powered on and awake, with NEXORA running, during the trading session.

These are paper trades. No real money is being used.

## Step 3 — Let Your Bots Build Their Records

Here is the recorded paper-trading progress from December 15–18:

| Bot | Strategy | Paper sessions | Closed trades | Net P/L |
|---|---|---:|---:|---:|
| Orbit | Trend | 4 / 60 | 7 / 100 | +$0.08 |
| Blaze | Breakout | 2 / 60 | 2 / 100 | +$0.01 |
| Vega | ORB | 1 / 60 | 1 / 100 | +$0.05 |
| Echo | Mean Reversion | 0 / 60 | 0 / 100 | — |

Each bot needs at least 60 qualifying trading sessions, approximately three months of market activity.

Because the bots currently make relatively few trades per day, reaching 100 closed trades could take longer than three months.

They must also:
- Remain profitable after double-counted fees.
- Stay within their drawdown budgets.
- Pass statistical validation.
- Have zero safety incidents.

Some bots may never graduate. That's intentional. NEXORA is designed to reject strategies that cannot demonstrate sufficient evidence of performance.

Track their progress on the **Real Money** screen.

**Important:** Changing a bot's settings through the Strategy Pipeline creates a new version and resets its graduation progress.

## Step 4 — Activate Live Trading When Eligible

Once at least one bot displays **GRADUATED**:

1. Open Broker Setup.
2. Add your live Alpaca API credentials.
3. Keep your live credentials separate from your paper-trading credentials.
4. Open the Real Money screen.
5. Configure your daily spending cap.
6. Configure your daily maximum loss.
7. Configure your weekly maximum loss.
8. Enter `TRADE REAL MONEY`.
9. Activate the hands-off switch.

NEXORA will then be authorized to start live sessions automatically using graduated bots only.

If a loss limit is reached, NEXORA initiates its emergency shutdown and sends you a Discord DM.

The Kill Switch in the top navigation bar is available for emergency intervention.

---

# NEXORA 2.0.0

**Research smarter. Compete harder. Learn continuously. Trade responsibly.**

Ten phases of development, one unified platform, and a controlled progression from research to real-world execution.

Your bots must earn their place in the live market. No shortcuts. No automatic exceptions. Just measurable performance and strict risk controls.
