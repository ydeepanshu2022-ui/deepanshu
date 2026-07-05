# Master Trade Scanner — Full 11-Skill Pre-Trade Workflow

## Purpose

This is the **single skill to run before ANY trade entry**. It merges all 11 individual skills into one ordered workflow. No trade is valid unless all 11 checks pass.

Do not skip steps. Do not present a trade card until every check is complete.

---

## The 11 Skills This Merges

| # | Skill | Role in Workflow |
|---|-------|-----------------|
| 1 | `resolve_market_time_and_calendar` | Gate: confirm market open, days to expiry |
| 2 | `fii-dii-flow-tracker` | Macro bias: institutional buying or selling? |
| 3 | `india-news-tracker` | Catalyst: is there a 3-day news trigger? |
| 4 | `alphagbm-iv-rank` | Option cost: is IV cheap or expensive? |
| 5 | `technical-analyst` | Chart: support, resistance, entry zone |
| 6 | `multi-timeframe-analysis` | Alignment: weekly + daily agree? Confluence score |
| 7 | `rsi-divergence` | Momentum: is RSI confirming or diverging? |
| 8 | `options-strategy-advisor` | Strike: correct strike, CE vs PE, lot check |
| 9 | `stop-loss-strategies` | SL: ATR-based stock SL + option premium SL |
| 10 | `trailing-stops` | Profit trail: GTT upgrade plan for 3-day hold |
| 11 | `alphagbm-take-profit` | Exit: scaled exit levels (50% at 20%, 25% at 35%) |
| 12 | `scenario-analyzer` | Risk: base/bull/bear scenario before entry |

---

## Entry Filters (ALL MUST PASS — no exceptions)

```
✅ RSI(14) between 50–70 for CE, OR between 70–85 for PE (exhaustion)
✅ Volume > 1.5× 20-day average
✅ Stock up >1% on entry day (for CE) OR down >1% (for PE)
✅ Weekly RSI < 70 for CE entries (not extended)
✅ MACD histogram positive (for CE) or turning negative (for PE)
✅ Multi-timeframe confluence score ≥ 4/6
✅ News catalyst resolves within 3 trading days
✅ Option lot cost within ₹10,000–₹16,000
✅ Not in F&O ban list
✅ Days to expiry ≥ 7 (avoid last week gamma risk)
```

If any filter fails → **SKIP THE TRADE**. No exceptions, no overrides.

---

## Step-by-Step Workflow

### PHASE 1 — Market Context (Run first, every time)

**Step 1: Time & Calendar**
```
Tool: resolve_market_time_and_calendar
Check: market open? What day? How many days to expiry?
Output: Trading day confirmed, expiry days count
```

**Step 2: FII/DII Flow Tracker**
```
WebSearch: "FII DII data today [date] cash market"
Sources: NSDL, MoneyControl, Trendlyne
Check:
  - FII net buyer or seller today?
  - DII net buyer or seller today?
  - Flow regime: Dual buy / FII sell+DII absorb / Dual sell?

Bias Output:
  Dual Buy → Strong CE bias
  FII buy + DII profit book → Mild CE bias
  FII sell + DII absorb → Neutral / cautious
  Dual Sell → PE bias or cash
```

**Step 3: India News Tracker**
```
WebSearch per stock: "[stock name] news [current week]"
Sources: MoneyControl, Economic Times, Business Standard, BSE filings
Check:
  - Is there a catalyst that resolves in ≤ 3 days?
  - Score news 1–10 for bullish/bearish impact
  - Does news support CE or PE?

Required: Minimum news score 6/10 to enter. Below 6 = skip.
```

**Step 4: AlphaGBM IV Rank**
```
API: GET /api/options/snapshot/<SYMBOL>
Fallback: India VIX proxy

IV Zone → Action:
  VIX < 12 (Very Low): Buy options — ALL trades are buying. Most favorable.
  VIX 12–15 (Low): Lean buy, acceptable
  VIX 15–18 (Moderate): Neutral — need stronger catalyst
  VIX > 18 (High): Avoid buying options — premiums too expensive
```

---

### PHASE 2 — Stock-Level Analysis (Run for each candidate)

**Step 5: Technical Analyst**
```
Tools: get_historical_technical_indicators, fetch_historical_candle_data
Fetch: SMA20, SMA50, ATR(14), ADX(14), pivot points

Identify:
  - Current trend (up/down/sideways)
  - Key support level (nearest below price)
  - Key resistance level (nearest above price)
  - Entry zone: ATM or 1-strike OTM, within ATR of current price
  - Extension: Is price > 2× ATR above SMA20? If yes → extended, wait for dip
```

**Step 6: Multi-Timeframe Analysis (3-Screen)**
```
Screen 1 — Weekly (interval 10080):
  Tools: get_historical_technical_indicators (interval=10080)
  Check: Weekly RSI, weekly trend direction
  Weekly RSI < 60: Healthy CE
  Weekly RSI 60–70: Caution CE, check daily carefully
  Weekly RSI > 70: ❌ No CE. Consider PE if daily also overbought.

Screen 2 — Daily (interval 1440):
  Check: Daily RSI, MACD histogram direction, ADX, SMA20 position

Screen 3 — Entry confirmation:
  Check: Stock up today? Volume confirmed?

Confluence Score (award 1 each):
  [ ] Weekly trend aligns with trade direction
  [ ] Daily RSI in valid zone (50–70 for CE, 70–85 for PE)
  [ ] MACD histogram positive (CE) or negative turning (PE)
  [ ] ADX > 20 (trend has strength)
  [ ] Price above SMA20 (CE) or below SMA20 (PE)
  [ ] Volume > 1.5× average today

Score ≥ 5 → ENTER full position (1 lot)
Score = 4 → ENTER cautiously (1 lot, tighter SL)
Score ≤ 3 → SKIP or WATCHLIST only
```

**Step 7: RSI Divergence**
```
Tools: get_historical_technical_indicators with detail='series' for last 90 days

Check the last 2–3 swing points:
  Bullish Regular Divergence: Price lower low + RSI higher low → ✅ CE confirmed
  Bullish Hidden Divergence: Price higher low + RSI lower low → ✅ CE continuation
  Bearish Regular Divergence: Price higher high + RSI lower high → ✅ PE signal
  Bearish Regular + Climactic Volume → ✅✅ STRONG PE signal

MACD Histogram check (additional):
  Histogram rising positive → Momentum building (CE ✅)
  Histogram positive but declining → Momentum fading (⚠️ caution for CE)
  Histogram turning negative from positive → Exit signal (❌ CE, consider PE)
```

---

### PHASE 3 — Options Setup (Run once per trade decision)

**Step 8: Options Strategy Advisor**
```
Given: Directional view, IV environment, 3-day hold

If VIX < 15: Simple long CE or long PE (buying is best)
Strike selection rule:
  ATM (within 0.5% of current price): Best for 3-day hold — fastest premium move
  1 strike OTM: Acceptable if ATM too expensive for budget
  2+ strikes OTM: Avoid — needs very large stock move to profit

Check lot cost:
  Tool: fno_mcx_contracts_search_tool (lot size)
  Tool: get_ltp (option premium)
  Cost = premium × lot size
  Must be ₹10,000–₹16,000. Outside this range → adjust strike.

Check F&O ban:
  WebSearch: "NSE F&O ban list today [date]"
  If banned → skip stock entirely
```

**Step 9: Stop-Loss Strategies (ATR-based)**
```
Calculate ATR(14) from get_historical_technical_indicators

Stock-level SL (structural):
  CE entry: Stock SL = Entry price - (ATR × 2.0) → round to nearest ₹5
  PE entry: Stock SL = Entry price + (ATR × 1.5) → round to nearest ₹5
  
  Bonus: If ATR stop coincides with SMA20 → DOUBLE CONFIRMATION. Strongest SL.

Option-level SL (mandatory GTT):
  SL GTT = Entry premium × 0.70 (30% loss triggers exit)
  
  Set on Groww IMMEDIATELY after entry. No entry without GTT set.
```

**Step 10: Trailing Stops — GTT Upgrade Plan**
```
Day 0 (Entry): Set SL GTT at -30% of premium (entry premium × 0.70)

Day 1 Close: Check premium
  If premium up +10% → Cancel old GTT. Set new SL GTT at entry premium (breakeven)
  If unchanged or down → Keep original GTT

Day 2 Close: Check premium
  If premium up +20% → Execute 50% exit (Target GTT). Move remaining SL GTT to +10%.
  If premium up +10% → SL GTT already at breakeven, hold.
  If below SL → Exit was already triggered

Day 3: Close ALL remaining positions regardless of P&L.
  Stock options near expiry decay rapidly. Never hold through expiry week risk.

GTT Update reminder: After each Day-close, manually update GTT on Groww.
```

**Step 11: AlphaGBM Take-Profit — Scaled Exit**
```
For 3-day stock option holds, use B2 front-weighted exit:

  Exit 1: Sell 50% at +20% premium gain
  Exit 2: Sell 25% at +35% premium gain
  Hold 3: Remaining 25% with ATR trail until Day 3 close

Manual implementation on Groww:
  Set Target GTT 1: +20% on 50% of qty
  After GTT 1 fires: Immediately set Target GTT 2: +35% on remaining 25%
  Day 3 EOD: Close final 25% at market

Do NOT hold 100% to one target. Front-loading exits protects against last-day decay.
```

---

### PHASE 4 — Final Risk Gate

**Step 12: Scenario Analyzer**
```
Before any entry, define 3 scenarios:

Base Case (50–55%): What happens if market does what it's been doing?
Bull Case (20–25%): What triggers a faster-than-expected win?
Bear Case (20–25%): What kills this trade?

Required: Bear case probability < 30% for entry.
If bear case ≥ 30% → reduce position to 0.5 lots or skip.

Key bear case triggers to check:
  - TCS/IT results this week? (Macro drag)
  - Any RBI/Fed event this week?
  - Any company-specific event risk (ex-dividend, court order)?
```

---

## The Final Trade Card

Only present this card AFTER all 12 steps complete. Do not present partial cards.

```
═══════════════════════════════════════════
TRADE CARD — [STOCK] [STRIKE] [CE/PE]
Date: [entry date] | Expiry: [expiry date]
═══════════════════════════════════════════
Stock Price: ₹[price]
Option: [symbol] | Premium: ₹[premium]
Lot Size: [qty] | Investment: ₹[total]

── ENTRY FILTERS ──────────────────────────
RSI(14):        [value] [✅/❌]
MACD Histogram: [value] [✅/❌]
Volume:         [value]x [✅/❌]
Stock move:     [+/-]% today [✅/❌]
Weekly RSI:     [value] [✅/❌]
Confluence:     [score]/6 [✅/❌]
News Score:     [score]/10 [✅/❌]
IV Environment: [VIX value] — [zone]
F&O Ban:        [Yes/No]

── TECHNICAL LEVELS ───────────────────────
Support:        ₹[level]
Resistance:     ₹[level]
ATR(14):        ₹[value]
SMA20:          ₹[value]
Extension:      [price - SMA20] pts

── TRADE SETUP ────────────────────────────
Entry:          ₹[premium] (Monday [time])
SL GTT:         ₹[premium × 0.70] (-30%)
Target GTT 1:   ₹[premium × 1.20] (+20%) — sell 50%
Target GTT 2:   ₹[premium × 1.35] (+35%) — sell 25%
Day 3 close:    Remaining 25% at market

Stock SL:       ₹[price - ATR×2] (CE) | ₹[price + ATR×1.5] (PE)

── TRAILING STOP PLAN ─────────────────────
Day 1 EOD: If +10% → move GTT to breakeven
Day 2 EOD: If +20% → 50% exit + tighten remaining to +10%
Day 3: Close all regardless

── SCENARIOS ──────────────────────────────
Base (55%): [description] → Trade [wins/loses]
Bull (25%): [description] → +[%] gain possible
Bear (20%): [description] → SL triggered / trade exits

── VERDICT ────────────────────────────────
Confidence: [X]/10
FII/DII: [bullish/neutral/bearish for this trade]
RSI Divergence: [bullish hidden / bearish regular / none]
Multi-TF Score: [X]/6
Recommendation: ✅ ENTER / ⚠️ WAIT / ❌ SKIP
═══════════════════════════════════════════
```

---

## Quick Triggers — When to Enter vs Wait vs Skip

| Situation | Action |
|-----------|--------|
| 6/6 confluence + all filters pass | ENTER at Monday open |
| 4-5/6 confluence + RSI ok + volume ok | ENTER with caution — 1 lot only |
| 3/6 confluence | WATCHLIST — wait for improvement |
| MACD histogram just turned negative | WAIT — don't enter CE today |
| Weekly RSI > 70 | DO NOT enter CE. Check PE instead. |
| Stock up >4% already today | WAIT for pullback — don't chase |
| F&O ban active | SKIP — no exceptions |
| Budget > ₹16,000 for 1 lot | SKIP — adjust strike or find cheaper stock |
| Days to expiry ≤ 5 | SKIP — time decay risk too high |
| Bear case scenario ≥ 30% | SKIP or half lot |

---

## How to Invoke This Skill

User says "check" at 9:15 AM → Run ALL 12 steps before any entry signal.

User says "scan for trades" → Run all 12 steps on top 5–7 candidates, present full comparison.

User says "should I enter [stock]?" → Run all 12 steps on that single stock, present trade card.

Never skip a step. Never present a card with missing checks. The point is that every trade is fully informed before money is risked.

---

## StockSharp Integration

**Repo:** `git clone https://github.com/StockSharp/StockSharp.git`
**Language:** C# (.NET) | **License:** Apache 2.0 | **Stars:** 10k+

StockSharp (S#) is an open-source algorithmic trading framework. It plugs into
this master skill at 4 specific steps where Groww MCP data is limited:

---

### WHERE StockSharp ENHANCES EACH STEP

#### Step 5 — Technical Analyst (S/R Levels)
Groww API returns ~1 month of daily candles. StockSharp can pull years of data.

```csharp
// Fetch 2 years of AMBUJACEM daily candles
var connector = new CsvConnector();
var series = connector.GetCandleSeries("AMBUJACEM", TimeSpan.FromDays(1));

// Calculate pivot points across full history
var pivots = new PivotPointIndicator();
series.ForEach(c => pivots.Process(c));
```

Use case: Identify support/resistance levels based on 2-year history, not just
1 month. The ₹394 AMBUJACEM low (6M chart) is a real support — StockSharp
finds these levels from longer data automatically.

---

#### Step 6 — Multi-Timeframe Analysis (Confluence Score)
StockSharp has 70+ built-in indicators. Run all simultaneously on multiple
timeframes without separate API calls.

```csharp
// Run RSI, MACD, ATR, ADX on both daily and weekly in one pass
var rsi  = new RelativeStrengthIndex { Length = 14 };
var macd = new MovingAverageConvergenceDivergenceSignal();
var atr  = new AverageTrueRange { Length = 14 };
var adx  = new AverageDirectionalIndex { Length = 14 };

// Score confluence automatically
int score = 0;
if (rsi.GetCurrentValue() is > 50 and < 70) score++;
if (macd.GetCurrentValue() > 0) score++;
if (adx.GetCurrentValue() > 20) score++;
// ... etc
```

---

#### Step 7 — RSI Divergence (Accuracy)
Manual divergence detection is error-prone. StockSharp can scan for divergences
algorithmically across the full price history.

```csharp
// Detect RSI divergence on swing points automatically
var divergence = new BullishDivergenceStrategy
{
    RsiLength = 14,
    SwingLookback = 5,  // look at last 5 swing points
};
divergence.Process(candles);
var signal = divergence.IsActive; // true = bullish divergence confirmed
```

---

#### Step 9 — Stop-Loss Strategies (Backtested ATR multiplier)
The skill uses ATR × 2.0 as the multiplier. Is 2.0 optimal or should it be
1.5 or 2.5? StockSharp can backtest which multiplier had the best R:R historically.

```csharp
// Backtest ATR stop multipliers over 2 years
foreach (var multiplier in new[] { 1.5, 2.0, 2.5 })
{
    var strategy = new AtrStopStrategy("AMBUJACEM")
    {
        AtrMultiplier = multiplier,
        HoldDays = 3,
    };
    var result = Tester.Run(strategy, from: "2024-01-01", to: "2026-07-01");
    Console.WriteLine($"Multiplier {multiplier}: WinRate={result.WinRate}% RR={result.AvgRR}");
}
```

---

### BACKTESTING THE MASTER SKILL STRATEGY

Before taking any new trade setup, backtest it in StockSharp first:

```csharp
// Full master skill strategy backtest
var strategy = new MasterScannerStrategy
{
    // Entry filters
    DailyRsiMin = 50, DailyRsiMax = 70,
    WeeklyRsiMax = 70,
    MacdHistogramMin = 0,        // must be positive
    VolumeMultiplierMin = 1.5m,
    MinDayChangePercent = 1.0m,

    // Exit rules
    TargetPercent = 20,
    StopPercent = 30,
    MaxHoldDays = 3,

    // Universe
    Symbols = new[] { "AMBUJACEM", "HCLTECH", "ZYDUSLIFE", "DLF" }
};

var result = Tester.Run(strategy, from: "2024-01-01", to: "2026-07-01");
Console.WriteLine($"Win rate: {result.WinRate}%");
Console.WriteLine($"Avg profit: {result.AvgProfit}%");
Console.WriteLine($"Max drawdown: {result.MaxDrawdown}%");
```

---

### QUICK SETUP (Mac/Windows)

```bash
# Clone
git clone https://github.com/StockSharp/StockSharp.git
cd StockSharp

# Install .NET 8 SDK first: https://dotnet.microsoft.com/download
dotnet build

# Run Designer (visual strategy builder — no code needed)
cd Designer
dotnet run
```

StockSharp Designer = drag-and-drop strategy builder. You can build the master
skill entry filters visually and backtest without writing C#.

---

### DATA SOURCE FOR INDIA (NSE)

StockSharp does not have a native NSE/Groww connector. Use these workarounds:

| Option | How |
|--------|-----|
| **Groww CSV export** | Export historical data from Groww → load into StockSharp via CsvConnector |
| **Yahoo Finance** | Use `yfinance` Python → export CSV → load into StockSharp |
| **NSE website** | Download Bhavcopy (daily OHLCV for all NSE stocks) → CsvConnector |
| **AlphaGBM API** | If API key obtained, pipe data into StockSharp for analysis |

NSE Bhavcopy URL (free, daily):
```
https://www.nseindia.com/products/content/equities/equities/archieve_eq.htm
```

---

## Skills Merged Into This Workflow

This skill is a meta-orchestrator. The individual skill files contain detailed tool
usage, fallback handling, and deeper methodology:

- `../fii-dii-flow-tracker/`
- `../india-news-tracker/`
- `../alphagbm-iv-rank/`
- `../technical-analyst/`
- `../multi-timeframe-analysis/`
- `../rsi-divergence/`
- `../options-strategy-advisor/`
- `../stop-loss-strategies/`
- `../trailing-stops/`
- `../alphagbm-take-profit/`
- `../scenario-analyzer/`
