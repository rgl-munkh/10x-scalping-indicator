# 10x Gold Scalping System — Pine Script v6

Three mechanical XAUUSD scalping strategies in a unified TradingView system:
one **indicator** (visual overlays + alerts) and one **strategy** (backtesting).

## Strategies

| # | Name | HTF | LTF | Trigger | Entry Model |
|---|------|-----|-----|---------|-------------|
| 1 | Liquidity Sweep + OB + IFVG | 15m–30m | 1m–5m | Liquidity sweep → BOS | IFVG after LTF CHOCH in HTF OB zone |
| 2 | Trend + S/D + Breaker | 1H | 5m | 2+ BOS trend | Breaker block after LTF CHOCH in HTF S/D zone |
| 3 | CHOCH + FVG + IFVG | 1H–4H | 5m–15m | 3+ BOS → CHOCH reversal | IFVG after rejection in HTF FVG |

All three follow: **HTF setup → LTF confirmation → precise entry → liquidity target**

## Files

- `10x_scalping_indicator.pine` — Overlay indicator with zone boxes, BOS/CHOCH labels, liquidity lines, entry/SL/TP markers, dashboard, and alert conditions
- `10x_scalping_strategy.pine` — Backtestable strategy with identical core logic, risk-based position sizing, and strategy execution

## Installation

1. Open TradingView → Pine Editor
2. Create a new script, paste the contents of the desired `.pine` file
3. Click **Add to chart**
4. Navigate to XAUUSD on a 1m or 5m chart

## Configuration

### Strategy Selection
Use the **Strategy Mode** dropdown to choose one of the three strategies.
Set the **Higher Timeframe** input to match the recommended HTF for your chosen strategy.

### Key Inputs

| Input | Default | Notes |
|-------|---------|-------|
| Strategy Mode | 1: Sweep+OB+IFVG | Select strategy |
| Entry Type | Market | Market (immediate) or Limit (at zone edge) |
| Higher Timeframe | 30 | Set to 15/30 for S1, 60 for S2, 60/240 for S3 |
| Swing Lookback | 5 | Bars for pivot detection; lower = more sensitive |
| Large Candle ATR Mult | 1.5 | Threshold for S/D zone impulse candles |
| Equal H/L ATR Tolerance | 0.3 | Proximity for equal high/low liquidity pools |
| Zone Mitigation by Close | Off | On = zones mitigated only by candle close |
| Max Zones Per Type | 5 | Limits drawn zones to keep chart clean |

### Strategy-Only Inputs (Backtester)

| Input | Default | Notes |
|-------|---------|-------|
| Risk % of Equity | 2.0 | Position sized by risk per trade |
| Max Open Trades | 3 | Caps concurrent positions |

### Visual Toggles
Each element (BOS, CHOCH, OB, S/D, FVG, IFVG, Breaker, Liquidity, Entry/SL/TP, Dashboard) can be toggled independently.

## Color Legend

| Element | Bullish | Bearish |
|---------|---------|---------|
| Order Block | Teal | Red |
| Supply/Demand | Blue | Purple |
| FVG | Green | Maroon |
| IFVG | Lime | Fuchsia |
| Breaker Block | Aqua | Orange |
| BOS label | Teal | Red |
| CHOCH label | Yellow | Yellow |
| Liquidity | Gray dashed | Gray dashed |

## Dashboard

The top-right table shows:
- Active strategy name
- HTF timeframe and trend direction
- HTF BOS count
- LTF trend direction
- Current setup state (Scanning → Sweep → OB Active → In Zone → Confirmed → Entry)
- Signal status (strategy file also shows open trades and P&L)

## Alerts (Indicator Only)

Five alert conditions are available:
- **10x Long Entry** — Long entry signal fires
- **10x Short Entry** — Short entry signal fires
- **10x Entry (Any)** — Any direction entry
- **10x LTF CHOCH** — Change of Character on chart timeframe
- **10x LTF BOS** — Break of Structure on chart timeframe

## How the State Machine Works

Each strategy follows a multi-step state machine:

```
State 0: Scanning — waiting for HTF trigger
State 1: HTF trigger detected — waiting for next HTF confirmation
State 2: Zone active — waiting for price to pull back into zone
State 3: In zone — waiting for LTF confirmation (CHOCH/MSS)
State 4: Confirmed — waiting for entry model (IFVG or Breaker)
  → ENTRY SIGNAL → resets to State 0
```

Timeout: if 50 bars pass after LTF confirmation without the entry model forming, the setup resets.

## Tips

- Gold (XAUUSD) has high volatility — the default ATR multipliers are calibrated for it
- Always verify your chart timeframe matches the recommended LTF for your strategy
- Use the indicator file for live trading with alerts; use the strategy file for backtesting and parameter tuning
- Start with default settings, then adjust Swing Lookback and ATR Mult based on your observations
