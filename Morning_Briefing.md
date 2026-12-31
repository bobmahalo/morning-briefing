# ☕ Antigravity Morning Briefing: Macro, Volatility & Screened Issuers
**Generated:** `2026-12-31 04:57 HST · 09:57 EST · 14:57 UTC` | **Quote Regime:** `LIVE RTH` | **Data Budget:** `$0/mo` Primary Feeds Only

[☕ Daily Morning Briefing](https://bobmahalo.github.io/morning-briefing/) | [🗂️ Single Stock Directory](https://bobmahalo.github.io/Single-Stock-Scan/) | [🗄️ Open SEC Data Lake](https://bobmahalo.github.io/morning-briefing/DATA_LAKE.html)

> **🏛️ True Stock Ownership & Custody Education:** Holding shares in broker "Street Name" means you only hold a beneficial entitlement while Cede & Co. holds legal title. Learn how Direct Registration (DRS) protects your shares from broker insolvency and short-lending at **[WhyDRS.org](https://www.whydrs.org)** ([Advocacy](https://www.whydrs.org/advocacy) | [Free Resources](https://www.whydrs.org/free-resources)).

> **Disclaimer:** *This report is for educational and informational purposes only and does not constitute financial advice. The author is not a licensed financial advisor. All investments carry risk, and you should conduct your own due diligence before making any financial decisions.*

---

## ☕ Daily Market Read — *Relief Bounce Inside Unresolved Stress*

On the surface, equity volatility has cooled from recent stress, yet primary trend structure remains unreclaimed. SPY closed the last completed session at $729.61 (trading near $726.09 live RTH)—1.1% below its $738.07 200D SMA (-6.3% off 52W highs), while sitting 8.0% above its $675.33 100W floor. VIX has de-escalated to 16.82 (-53.1% off its 35.89 60D peak) with VIX/VIX3M back in calm contango (0.88x), even as broader risk proxies remain in deeper drawdown (QQQ -11.8% at 27.4% 20D RV; IWM -14.0% at 18.7% RV). Aggregate U.S. equity valuation remains historically elevated at 240.7% of nominal GDP ($79.59T total CIK-deduped U.S. equity cap).

Under the hood, options markets are not compensating short-volatility risk: SPY implied volatility at 13.2% sits 7.1 vol points below 20D realized volatility (20.2% RV; -7.1% VRP), and across the 22 screened issuers below, 3 liquid names also carry negative VRP while 12 clear positive-VRP liquidity criteria. The active Dec/Jan Unpin Window (Monthly OpEx 2027-01-15) and shortened holiday liquidity can temporarily compress front-end implied volatility via self-limiting dealer hedging flows ahead of January positioning resets. High-yield credit spreads sit at 351 bps and tightening—elevated concavity (49 bps below the 400 bps structural tripwire), while the CCC distressed tail sits at 1,335 bps (18.14% effective yield), and Moody's BAA10Y (157.0 bps) sits just below its 158.8 bps 200D average. Across macro plumbing, the 10Y Treasury yields 5.06% (+2.90% TIPS real hurdle), Fed policy is tightening at 4.00%–4.25%, Fed net liquidity is expanding at $5.86T (+$27B over 30D), and FINRA margin leverage (3.19x Free Cash, -6.0% MoM) is in an active deleveraging unwind.

At key structural levels, volatility de-escalation has eased immediate stress, though SPY still awaits a full-volume Friday weekly close reclaiming its $738.07 200D SMA, while dealer GEX frames the near-term range between the $720.00 Put Wall and $750.00 Call Wall (zero-gamma flip at $736.60). Across defensive alternatives, GLD ($322.23 vs. $363.43 100W SMA) remains in a structural downtrend on both an absolute basis and relative to SPY, while 3M T-Bills set a 4.46% risk-free cash hurdle. Across the 22 screened issuers in Section 2, 12 meet all objective zone, earnings-clearance, positive-VRP, and option-liquidity criteria (SIG, LRN, PYPL, ADBE, DECK, INTU (+6 more)); 10 carry volatility, thin-options, or 10-K audit flags.

*Deterministic prose synthesis of Sections 0–2 (`strategies/daily_market_read.py`); objective regime diagnostics for educational reference only.*

---

## Section 0: Market Mood, Total US Equity Capital Flow & Options Climate

> **🇺🇸 TOTAL US MARKET CAP: $79.59T** · `-$709.53B (-0.88%) 1d` · `4,031 of 5,311 companies`  
> *Flow Basis: Prior Close / Delayed Screener Snapshot (Nasdaq Public Screener) · CIK-Deduplicated (1 primary ticker / SEC CIK)*

| Total US Equity MCap (`$0` CIK-Deduped) | Buffett Indicator (`MCap / Nominal GDP`) | FINRA Margin Debt `% MCap` | Fed Net Liquidity `% MCap` |
| :---: | :---: | :---: | :---: |
| **$79.59T** (267 split-guarded) | **240.7%** (`$33.07T` Q3 2026) | **1.71%** (`$1.36T` Nov 2026) | **7.36%** (`$5.86T`) |

> **⚡ Options Climate Strip (`LIVE RTH`):** `VIX / VIX3M` *(Prior Close)*: **16.82 / 19.12** (`0.880x (Calm Slope — Contango)`) · `SPY VRP` (`Schwab 29D ATM IV · Live OPRA`): **IV 13.2% vs. 20D RV 20.2% → `-7.1%`** · Vomma Caution: **Clear (`VIX >= 15`)** · **NEGATIVE VRP (IV ≤ 20D RV) · Realized Vol Exceeds Implied Vol**

### 🌐 Global Benchmark Strip (Daily Cross-Asset Pulse)
> 📸 **PRIOR CLOSE:** Completed-Session Close `2026-12-30` · Fetched 2026-12-31 14:57 UTC

| **S&P 500**<br>`^GSPC` | **NASDAQ Comp**<br>`^IXIC` | **Russell 2000**<br>`^RUT` | **US 10Y Yield**<br>`^TNX` | **WTI Crude**<br>`CL=F` | **Gold**<br>`GC=F` | **Bitcoin**<br>`BTC-USD` | **VIX**<br>`^VIX` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **7,331.4** | **24,729.8** | **2,645.2** | **5.06%** | **$76.36** | **$3,533.60** | **$49,938** | **16.82** |
| `-0.84% 🔴` | `-0.83% 🔴` | `-1.53% 🔴` | `-1 bps 🟢` | `-3.26% 🟢` | `-0.86% 🔴` | `+3.97% 🟢` | `+1.27 🔴` |

### 🧭 Macro Regime & Economic Vitals
> 📅 **Macro Vitals Baseline:** As of `2026-12-31` (Current)

```text
┌─────────────────────────────────────────────────────────────────────────────────────┐
│ MACRO REGIME & SYSTEM LIQUIDITY RADAR                                               │
├─────────────────────────────────────────────────────────────────────────────────────┤
│ • Macro Weather Phase: REFLATION (Growth Accelerating | Inflation Rising)           │
│ • Fed Net Liquidity:   $5.86T (+$27B 30-Day Trend [Expanding])                      │
│ • Yield Curve (10Y-2Y): +23 bps (Bear Steepening - Long-End Term Premium Expansion) │
│ • Credit Risk (HY OAS): 351 bps (-7 bps [Tightening]) - Elevated Concavity          │
│ • Margin Debt (FINRA): $1.36T (3.19x Free Cash | -6.0% MoM [Deleveraging Unwind])   │
│ • Allocation Posture:  60% Core | 15% Turnarounds | 5% Net-Nets | 20% Cash/T-Bill   │
└─────────────────────────────────────────────────────────────────────────────────────┘
```

| Economic Vital | Current Level | Prior Period | Directional Trend | Economic Context |
| :--- | :---: | :---: | :---: | :--- |
| **Real GDP Growth** | **+4.3%** | +2.2% | 📈 Accelerating | Annualized real GDP growth (FRED A191RL1Q225SBEA); QoQ pace shift *(Q3 2026)* |
| **Core CPI Inflation** | **2.9%** | 2.6% | 📈 Accelerating | Ex-Food & Energy YoY (FRED CPILFESL) *(Nov 2026)* |
| **Core PCE Inflation** | **3.4%** | 3.3% | 📈 Accelerating | Federal Reserve primary Core PCE inflation YoY (FRED PCEPILFE) *(Nov 2026)* |
| **Fed Funds Rate** | **4.00%–4.25%** | 3.75%–4.00% | 📈 Tightening | Federal Reserve policy target range & EFFR (FRED DFEDTARL/U, DFF) *(2026-12-31)* |
| **10Y - 2Y Spread** | **+23 bps** | 19 bps | 📈 Bear Steepening | 10Y (5.06%) minus 2Y (4.83%) vs. 30d prior (4.93% / 4.74%) *(2026-12-30)* |
| **10Y Real Yield (TIPS)** | **+2.90%** | +2.78% | 📈 Restrictive Hurdle | 10Y TIPS Real Yield (Nominal 10Y minus Breakeven Inflation); institutional real discount-rate hurdle (>2.0% compresses high-multiple growth). *(2026-12-30)* |
| **30Y Mortgage Spread** | **+215 bps (7.21%)** | +235 bps | 📉 Spread Compressing | 30Y Fixed Mortgage (7.21%) minus 10Y Treasury (+215 bps vs. ~170 bps norm); gauges MBS negative convexity and rate-volatility tax. *(2026-12-24)* |
| **Fed Net Liquidity** | **$5.86T** | $5.83T | 📈 +$27B 30D Trend | Net Liquidity Proxy (WALCL - TGA - ON RRP) tracking commercial bank reserve plumbing *(2026-12-23)* |
| **Credit Risk (HY OAS)** | **351 bps** | 358 bps | 📉 Tightening | ICE BofA US High Yield Index Option-Adjusted Spread (FRED BAMLH0A0HYM2); leading indicator for corporate default risk and market liquidity. *(Dec 29, 2026)* |
| **FINRA Margin Debt** | **$1.36T (3.19x Cash)** | $1.45T (3.42x) | 📉 -6.0% MoM (Deleveraging Unwind) | FINRA Rule 4521(d) Margin Debt ($1.36T) vs. Free Credit Cash ($427.1B); structural dry-tinder leverage gauge (monthly, ~3-week lag). *(Nov 2026)* |

<details markdown="1">
<summary>💡 <b>How to Read the Yield Curve & Fed Net Liquidity (Click to Expand Guide)</b></summary>

> **The Treasury Yield Curve (10Y - 2Y Spread):** Plots short-term vs. long-term U.S. government borrowing costs to diagnose monetary cycle transitions.

| Yield Curve Regime | Spread Condition | Economic & Market Transmission Mechanism |
| :--- | :---: | :--- |
| **1. Inverted Curve** | `10Y - 2Y < 0 bps` | Short-term rates exceed long-term rates as the bond market prices in restrictive monetary policy and future economic contraction. |
| **2. Bull Steepening** | `Un-Inverting (2Y Drops)` | Front-end yields fall faster than long-end yields as the Fed cuts rates into slowing growth—completing the classic late-cycle transition. |
| **3. Bear Steepening** | `10Y Surges Faster` | Long-term yields rise faster than short-term yields as investors demand higher term premium to absorb Treasury coupon supply and fiscal deficits. |
| **4. Normal Upward Sloping** | `10Y - 2Y > +50 bps` | Baseline expansionary state where long-term lenders receive standard maturity risk premium; favorable for credit creation. |
| **5. 10Y Real Yield (TIPS)** | `Nominal 10Y − Breakeven` | The true inflation-adjusted institutional hurdle rate (`> +2.00%` compresses speculative long-duration multiples and favors current cash-flow compounders). |
| **6. 30Y Mortgage Spread** | `30Y Mtg − 10Y Tsy` | Measures **MBS Negative Convexity** and interest-rate volatility tax (`> +230 bps` vs. `~170 bps` historical norm signals dealer duration-hedging friction and Fed MBS runoff pressure). |

---

> **Fed Net Liquidity Proxy ($\text{WALCL} - \text{TGA} - \text{ON RRP}$):** Valuation models tell you what an asset is *worth*; balance-sheet plumbing tracks whether net central-bank liquidity is expanding or contracting.
> $$\text{Net Liquidity Proxy} = \text{Fed Total Assets (WALCL)} - \text{Treasury General Account (TGA)} - \text{Overnight Reverse Repo (ON RRP)}$$

| Plumbing Component | Ledger Role & Window | Commercial Bank Reserve Transmission |
| :--- | :--- | :--- |
| **Accounting Identity** | `WALCL − TGA − ON RRP` | On the Fed's liability ledger, $\text{Assets} \approx \text{Commercial Bank Reserves} + \text{Currency in Circulation} + \text{TGA} + \text{ON RRP}$. Because currency in circulation (`~$2.3T`) moves slowly over 30-day windows, deducting `TGA` and `ON RRP` serves as a high-frequency **Net Liquidity Proxy** tracking changes in commercial bank reserves (earning `IORB`). |
| **Treasury General Account (`TGA`)** | Government Checking Account | Tax receipts and net bond settlements move cash out of commercial bank reserves into the `TGA`; Treasury spending injects reserves back into banks (`±$50B–$100B` weekly tax/settlement noise is normal). |
| **Overnight Reverse Repo (`ON RRP`)** | `12:45–1:15 PM EST` Rate Floor | Cash parked overnight in BoNY Tri-Party accounts by **Rule 2a-7 Government MMFs (`90%–98%`)** and **GSEs**—rarely commercial banks (`<0.01%` historically, as banks earn `+10–15 bps` more in `IORB`). MMFs compress `WAM` ($\le 60\text{ days}$) into `ON RRP` during hike cycles and extend into T-Bills when hikes pause. |
| **Why `ON RRP` & Reserve Floors Matter** | T-Bill Supply Absorption | MMFs are barred by SEC Rule 2a-7 from buying equities. When `ON RRP` drains into T-Bills, MMFs absorb Treasury issuance so fiscal deficits do not drain **Commercial Bank Reserves**. Post-QT reserve management purchases (`~$40B/mo` T-Bills) help stabilize ample reserve balances once `ON RRP` is depleted. |
| **Standing Repo Facility (`SRF`)** | `8:15 AM & 1:30 PM EST` Ceiling | Injects cash at the Upper Band against Treasury/Agency collateral. Ignore small `$25M–$105M` backup plumbing tests and 1-day quarter-end dealer `FICC/GSD` window dressing; only **multi-day non-turn SRF usage (`$5B–$100B+`) with `BGCR/SOFR` above the Upper Band** signals tighter bank reserve conditions. |

---

> **Corporate Credit Risk & High Yield OAS (ICE BofA Option-Adjusted Spread):** The institutional bond-market indicator separating equity narratives from debt market reality.
> Spreads measure the yield premium investors demand to hold high-yield corporate bonds over risk-free U.S. Treasuries of matching duration.

| Credit Spread Regime | Spread Range | Transmission & Portfolio Posture |
| :--- | :---: | :--- |
| **1. Benign Risk Appetite** | `< 350 bps` | Refinancing windows are wide open. Corporate default risk is subdued; multiple expansion is supported across equities and Cash-Secured Puts operate with high margin of safety. |
| **2. Elevated Concavity** | `350–500 bps` | Secondary debt markets demand higher risk premia. Weakest borrowers encounter yield resistance; tighten margin-of-safety hurdles on indebted turnaround equities. |
| **3. Credit Contraction / Panic** | `> 500 bps` | Primary junk bond issuance freezes; secondary market discounts distressed debt (e.g., yields $>15\%$, high probability of default). Severe equity dilution or wipeout risk; prioritize Net-Nets and zero-debt compounders. |

---

> **The Three Structural Credit & Volatility Tripwires:** Concrete circuit breakers to distinguish routine market consolidations from systemic liquidity contagion.

| Structural Tripwire | Critical Threshold | Regime Meaning & Institutional Transmission |
| :--- | :---: | :--- |
| **1. Volatility Regime (`VIX`)** | `VIX > 23.0` | Implied volatility escapes ordinary regime distributions, signaling that institutional hedging has transitioned from orderly skew pricing into elevated tail-risk hedging and stressed dispersion. |
| **2. Credit Health (`HYG` / HY OAS)** | `HYG < $76` or `HY OAS > 400 bps` | Junk credit breaks structural support. Because institutional bond desks prioritize solvency and recovery rates over equity stories, credit spreads have historically widened ahead of major equity drawdowns (median historical lead time ~7 months across tightening cycles). |
| **3. Risk-Free Hurdle (`10Y Yield`)** | `US10Y > 5.24%` | Sovereign benchmark yields pierce the inverse P/E earnings yield of the S&P 500, creating an institutional hurdle rate where risk-free coupons trigger large-scale reallocation out of high-multiple equities. |

---

> **Hierarchy of Market Signals & Conflict Resolution Rules:** When indicators flash conflicting signals, enforce this explicit precedence ladder:

| Precedence Priority | Dominant Force | Subordinated Narrative | Operational Precedence Rule |
| :--- | :--- | :--- | :--- |
| **Priority 1** | **Debt Solvency & Credit Spreads** | Equity Valuation & Momentum | If corporate credit spreads blow out (`HY OAS > 400 bps`), equity narrative momentum is subordinated. Enforce liquidation floors. |
| **Priority 2** | **Front-Month Options Flows (OpEx)** | Multi-Month Macro Forecasts | Inside a 30-day OpEx window, dealer hedging obligations (`vanna`, `charm`, `gamma`) dictate immediate price action. Do not short structural dealer buybacks on Day 1 post-event pops based on distant macro worries. |
| **Priority 3** | **Central Bank Tightening** | Calendar Seasonality | A central bank actively hiking into an inverted yield curve or softening ISM backlogs invalidates post-midterm seasonal tailwinds (the 2018 trap). Deploying reserve cash aggressively into active late-cycle rate hikes has historically carried adverse forward return asymmetry. |
| **Priority 4** | **Emergency Margin Liquidity** | Multi-Year Safe-Haven Status | In the first 72 hours of an acute dollar liquidity squeeze, sovereign entities and levered funds sell liquid gold and Treasuries to meet margin calls. Enter hedges AFTER the initial margin liquidation wave exhausts. |
| **Priority 5** | **Single-Stock Balance Sheets** | Broad Index Technical Breaks | A net-cash compounder does not care about an S&P 500 200-day moving average breakdown. Trailing technical breakdown stops tend to whipsaw quality single stocks on routine index volatility; reserve index trend stops strictly for `VOO`/`SPY`. |

</details>

<details markdown="1">
<summary>🔥 <b>FINRA Margin Leverage Radar (🔴 3.19x Free Cash — Deleveraging Unwind): Why Margin Debt Is an Amplifier, Not a Trigger (Click to Expand)</b></summary>

> **The Munger Plumbing Rule — Dry Tinder vs. The Spark:**
> Elevated margin debt **has little timing meaning on its own unless something in market plumbing actually breaks.** Because nominal margin debt naturally grows alongside S&P 500 market cap and is reported monthly by FINRA (`Rule 4521(d)`) with a ~3-week lag, high margin balances can persist quietly for months or years during calm uptrends.
>
> **Why We Track It (The Pullback Amplifier):**
> Think of **Margin Debt vs. Free Cash (`3.19x Free Cash`)** as the **pile of dry brush**, and **VIX / HY Credit Spreads / GEX Put Walls** as the **spark**. When accounts carry `$3.19` of borrowed margin debt for every `$1.00` of uninvested brokerage cash, they have a thin liquidity cushion. **If a catalyst triggers a real pullback**, maintenance margin calls (`FINRA Rule 4210`) force mechanical, price-insensitive selling—acting as an **amplifier** that turns a routine dip into a steeper liquidation wave (which is what fills our deep-value Tranche 2 and Tranche 3 limit ladders at bargain prices).

| Reporting Month | Margin Debit Balances (Borrowed Debt) | Total Free Credit Cash (Uninvested Buffer) | Net Margin Balance (`Cash - Debt`) | Debt-to-Free-Cash Ratio | MoM Debt $\Delta\%$ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Nov 2026** | `$1.361T` (`$1,360,714M`) | `$427.1B` (`$214.4B` Cash + `$212.7B` Margin) | `-$0.934T` | **`3.19x`** | `-6.1%` |
| **Oct 2026** | `$1.448T` (`$1,448,360M`) | `$423.2B` (`$210.3B` Cash + `$212.9B` Margin) | `-$1.025T` | **`3.42x`** | `-2.1%` |
| **Sep 2026** | `$1.480T` (`$1,480,054M`) | `$433.9B` (`$215.3B` Cash + `$218.6B` Margin) | `-$1.046T` | **`3.41x`** | `+1.8%` |
| **Aug 2026** | `$1.454T` (`$1,453,832M`) | `$425.1B` (`$207.6B` Cash + `$217.5B` Margin) | `-$1.029T` | **`3.42x`** | `—` |

| Margin Leverage Regime | Ratio / Velocity Condition | How It Interacts With a Market Pullback |
| :--- | :---: | :--- |
| **🟢 1. Healthy Cash Buffer** | `< 3.0x Free Cash` | Uninvested brokerage cash cushions routine pullbacks; dips are met by organic buying rather than forced margin calls. |
| **🟡 2. Elevated Tinder (Amplifier Armed)** | `>= 3.0x Free Cash` | **Benign while VIX & HY OAS remain calm**, but acts as a **downside amplifier** if spot breaks below structural GEX put walls. |
| **🔴 3. Active Deleveraging Roll-Over** | `>= 3.0x & MoM <= -2.5%` | Margin calls are actively flushing levered accounts; avoid chasing early bounces and let lower limit tranches (`T2` / `T3`) catch the forced unwind. |

</details>

<details markdown="1">
<summary>🏛️ <b>U.S. Treasury Yield Curve &amp; ICE BofA Corporate Credit Ladder (10Y `5.06%` | BBB Yield `6.23%` | HY OAS `351 bps` — Click to Expand)</b></summary>

> **Treasury Yield Curve (US Treasury, as of `2026-12-30`):** `10Y–3M`: `+60 bps` | `10Y–2Y`: `+23 bps` | `30Y–5Y`: `+60 bps`

| Tenor | Nominal Yield | 30D Prior | 30D $\Delta$ | TIPS Real Yield | Implied Breakeven |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **1M** | **`4.33%`** | `4.28%` | `+5 bps` | `—` | `—` |
| **3M** | **`4.46%`** | `4.32%` | `+14 bps` | `—` | `—` |
| **6M** | **`4.62%`** | `4.50%` | `+12 bps` | `—` | `—` |
| **1Y** | **`4.74%`** | `4.64%` | `+10 bps` | `—` | `—` |
| **2Y** | **`4.83%`** | `4.74%` | `+9 bps` | `—` | `—` |
| **3Y** | **`4.84%`** | `4.74%` | `+10 bps` | `—` | `—` |
| **5Y** | **`4.87%`** | `4.76%` | `+11 bps` | `+2.72%` | `2.15%` |
| **7Y** | **`4.95%`** | `4.83%` | `+12 bps` | `+2.80%` | `2.15%` |
| **10Y** | **`5.06%`** | `4.93%` | `+13 bps` | `+2.90%` | `2.16%` |
| **20Y** | **`5.50%`** | `5.35%` | `+15 bps` | `+3.16%` | `2.34%` |
| **30Y** | **`5.47%`** | `5.31%` | `+16 bps` | `+3.31%` | `2.16%` |

> **ICE BofA Corporate Credit Curves (FRED, as of `2026-12-29`):** Broad market benchmark curves across credit tiers (distinct from issuer-specific secondary TRACE trades). `BBB–AAA Quality Spread`: `+75 bps` | `CCC–BB HY Dispersion`: `+1,131 bps`

| Credit Tier (ICE BofA) | OAS (bps) | 7D OAS $\Delta$ | Effective Yield (%) |
| :--- | :---: | :---: | :---: |
| **AAA Investment Grade** | **`46 bps`** | `-2 bps` | **`5.67%`** |
| **AA Investment Grade** | **`67 bps`** | `-1 bps` | **`5.76%`** |
| **Single-A Investment Grade** | **`79 bps`** | `-1 bps` | **`5.82%`** |
| **BBB Investment Grade (IG Floor)** | **`121 bps`** | `-1 bps` | **`6.23%`** |
| **Broad IG Corporate Master** | **`96 bps`** | `-1 bps` | **`5.99%`** |
| **BB High Yield (Cross-Over)** | **`204 bps`** | `-7 bps` | **`6.91%`** |
| **Single-B High Yield** | **`391 bps`** | `-8 bps` | **`8.76%`** |
| **CCC & Lower (Distressed Tail)** | **`1,335 bps`** | `-6 bps` | **`18.14%`** |
| **Broad High Yield Master** | **`351 bps`** | `-7 bps` | **`8.37%`** |

</details>

<details markdown="1">
<summary>🪙 <b>Metals, Miners &amp; Dollar Cross-Asset Radar (GDX/GLD `0.2299` | DXY `107.00` | Gold/WTI `46.3x` | GSR `87.7x` — Click to Expand)</b></summary>

> **Daily Cross-Asset Metals Pulse (As of `2026-12-30`):** Policy Fork: 🟡 Tightening / Strong-USD Caution (`2015` Policy Archetype) | 5D Control: ⚪ Normal Inverse (Gold & DXY opposing)

| Cross-Asset Metric | Live Reading | Regime &amp; Institutional Context |
| :--- | :---: | :--- |
| **`GDX / GLD` (Miners vs. Bullion)** | **`0.2299`** | ⚪ Above `200D` avg (`0.2204`) (`GDX $74.08` / `GLD $322.23`); 5D ratio change `-0.34%` (passive context; `HYP-04`/`HYP-06` miner gates retired). |
| **`GDX / SPY` (`20D` Equity-Beta Filter)** | **`-3.97%`** | ⚪ Lagging `SPY` (20D) — passive equity-beta diagnostic (miners carry equity-drawdown and dilution drag; not a Gold buy/sell gate). |
| **`DXY` vs. `200W` SMA &amp; Control** | **`107.00`** | ⚪ Strong-USD Regime (Above `200W`) vs. `200W SMA 102.16` (`+4.74%`); 5D `DXY` `+0.84%` vs. `GLD` `-2.26%` → ⚪ Normal Inverse (Gold & DXY opposing). |
| **`Gold × DXY` (FX-Adjusted Demand)** | **`344.79`** | Non-USD gold demand (`GLD × DXY / 100`, units `FX/oz`): 5D `-1.44%`, 20D `-0.42%`. |
| **Rolling `252D` OLS Betas (`GDX`)** | vs GLD `+1.54x` (`r=+0.88`); vs DXY `-4.83x` (`r=-0.50`) | Trailing `252D` OLS daily-return betas; 5D realized miner-to-gold torque: `+1.15x`. |
| **`Gold / WTI` (`GC=F / CL=F` Energy Margin)** | **`46.3x`** | Miner fuel-margin proxy (`GC=F $3,533.60` / `CL=F $76.36`); 20D ratio `+10.23%`. |
| **`Gold / Silver Ratio` (`GC=F / SI=F`)** | **`87.7x`** | ⚪ Elevated + Rising Real Yields (`DFII10 > 200D` — passive barometer; 20Y `HYP-45` audit showed cheap Silver lagged Gold `-5.80%/yr`) (`GC=F $3,533.60` / `SI=F $40.27`); `DFII10 +2.90%` vs. `200D +2.40%`; 20D ratio `+3.51%`. |

| Formula / Guardrail | Why This Metric (Not Raw `GLD / DXY` or `GDX / DXY`) |
| :--- | :--- |
| **Dimensional FX Hygiene (`Gold × DXY`)** | Gold is quoted in `USD/oz` while `DXY` is `FX/USD`. Dividing `GLD / DXY` produces squared-dollar units (`USD² / (oz·FX)`) that double-count dollar moves and mute simultaneous `Gold ↑ + DXY ↑` strength. Multiplying `GLD × DXY / 100` cancels `USD` to isolate non-USD global demand. |
| **Strong-USD Co-Rally Reality (`HYP-35` Retired)** | Over 20 years (`2007–2026`), Gold compounded `+10.26%/yr` during Strong-USD weeks (`DXY > 200W`) vs. `+6.41%/yr` during Weak-USD weeks (`28.5%` 13W co-rally rate), and locking Gold out when `DXY >= 200W` caused `5.88%/yr` drag. Treat `DXY` strictly as FX context, never a bearish Gold gate; miner ratios (`HYP-04`/`HYP-06`) are likewise passive context only. |
| **Energy Margin (`GC=F / CL=F`) Caveat** | Falling crude lowers mine diesel/power `AISC` costs alongside gold rebounds—expanding producer FCF from both ends—unless plunging oil signals recessionary contraction where miners trade as equities first and gold second. |
| **Spot GSR (`GC=F / SI=F`) Discipline (`HYP-45` Retired)** | Computed strictly from spot futures (`GC=F / SI=F`, never fee-decayed `GLD / SLV`). Our 20-year causal `HYP-45` audit (`1,032` weeks) falsified cheap-Silver rotation: even when `DFII10 <= 200D`, cheap Silver trailed Gold by `-3.59%/yr` (`+11.7%` vs. `+15.3%`), whereas rich Silver (`< 55`) under rising real yields averaged `-24.9%/yr`. Treat GSR strictly as a non-directional risk barometer, never a Silver-over-Gold buy trigger. |

</details>

🚨 **MACRO CATALYST COUNTDOWN:** ⚠️ in 8 Days: **Non-Farm Payrolls (NFP) & Unemployment** (2027-01-08) | ⚠️ in 13 Days: **Core CPI Inflation Data** (2027-01-13)

<details markdown="1">
<summary>📅 <b>Macro Event Radar: 45-Day IV Catalyst Breakdown (Click to Expand Table)</b></summary>

> **The Mechanics of Macro IV (Why Options Desks Care):**
> Heading into high-impact catalysts (FOMC, CPI, OPEX, QRA), market participants aggressively buy option protection, driving Implied Volatility (IV) to expand. The moment uncertainty is resolved, volatility collapses into an immediate **IV Crush**.
> For deep-value allocators, major macro catalysts create temporary liquidity air pockets—driving panic mispricings that fill our deterministic limit order tranches.

| Date | Catalyst Event | Countdown | Impact Tier | Options IV Reaction (Transmission Mechanism) |
| :--- | :--- | :---: | :---: | :--- |
| **2027-01-08** | Non-Farm Payrolls (NFP) & Unemployment | ⚠️ in 8 Days | ⚡ High | Labor market health gauge; sets recession vs soft-landing trajectory and front-end rate curve. |
| **2027-01-13** | Core CPI Inflation Data | ⚠️ in 13 Days | 🔥 Critical | Primary Fed inflation anchor; upside surprise drives yield spike & equity multiple compression. |
| **2027-01-14** | PPI Wholesale Inflation | ⚠️ in 14 Days | ⚡ High | Upstream wholesale pricing; leading indicator for corporate gross margin compression. |
| **2027-01-15** | Monthly OPEX | 📅 in 15 Days | 🔥 Critical | Dealer gamma expiry; unpinning of major strike magnets & synthetic delta hedge rebalancing. |
| **2027-01-27** | FOMC Rate Decision & Press Conference | 📅 in 27 Days | 🔥 Critical | Policy statement at 2:00 PM ET resets discount rate; post-decision press conference (2:30 PM ET) drives rapid IV crush. |
| **2027-02-03** | Treasury Quarterly Refunding Announcement (QRA) | 📅 in 34 Days | 🔥 Critical | Treasury auction supply shock; coupon supply drains dealer liquidity & term premium surges. |
| **2027-02-05** | Non-Farm Payrolls (NFP) & Unemployment | 📅 in 36 Days | ⚡ High | Labor market health gauge; sets recession vs soft-landing trajectory and front-end rate curve. |
| **2027-02-11** | Core CPI Inflation Data | 📅 in 42 Days | 🔥 Critical | Primary Fed inflation anchor; upside surprise drives yield spike & equity multiple compression. |
| **2027-02-12** | PPI Wholesale Inflation | 📅 in 43 Days | ⚡ High | Upstream wholesale pricing; leading indicator for corporate gross margin compression. |

</details>

<details markdown="1">
<summary>📘 <b>Section 0 Methodology & Provenance: CIK-Deduped Total US Market Cap, Liquidity Ratios & VRP Climate (Click to Expand)</b></summary>

> **Why CIK-Deduplication Matters (`$5T+` Double-Count Prevention):** Nasdaq's public equity screener reports combined company market capitalization across dual-class share classes (e.g., `GOOGL` and `GOOG`, `BRK-A` and `BRK-B`). Summing raw ticker rows double-counts mega-cap dual-class issuers. Anchoring strictly to **1 primary common ticker per SEC `CIK`** from `master_universe.sqlite` eliminates share-class double-counting while excluding ETFs and foreign `20-F` ADRs. Split-diverged issuers (`VER-1`: `> 15%` price-matched share-count divergence, `SEC Shares × Nasdaq Price` vs. `Nasdaq MCap`) use Nasdaq's split-adjusted market cap for the aggregate total while split-day return anomalies (`|pct_change| > 90%`) are excluded from the 1D dollar-flow sum. Because Nasdaq's public screener API reflects prior-close / delayed screener snapshots rather than live intraday RTH prints, 1D flow is labeled truthfully as a screener snapshot.

$$\Delta \$_{1\text{d}} = \sum_{i \in \text{CIK}} \left( M_{i,\text{curr}} - \frac{M_{i,\text{curr}}}{1 + r_{i,1\text{d}}} \right), \qquad \text{Buffett Indicator} = \frac{\sum M_{i,\text{curr}}}{\text{Nominal US GDP (FRED GDP)}}$$

| Metric | Exact Formula / Rule | Primary `$0/mo` Origin |
| :--- | :--- | :--- |
| **Total US Equity MCap** | Sum of `market_cap_nasdaq` across unique SEC `CIK`s (`4,031` / `5,311` covered; `0` dup CIKs dropped) | SEC EDGAR `company_tickers.json` + Nasdaq Public Screener |
| **1D Dollar Flow** | Exact prior-close inversion $M_{\text{curr}} / (1 + r_{1\text{d}})$; `2` split-day outliers (`abs(r) > 90%`) excluded | Nasdaq Screener `pctchange` / `netchange` (`Prior Close / Delayed Screener Snapshot (Nasdaq Public Screener)`) |
| **Buffett Indicator** | Total CIK-Deduped US MCap divided by Quarterly SAAR Nominal GDP | FRED Series `GDP` (Billions USD, SAAR) |
| **FINRA Margin `% MCap`** | FINRA Rule 4521(d) Customer Margin Debit Balances divided by Total US MCap | FINRA Margin Statistics (`~3-week` monthly publication lag) |
| **Fed Net Liquidity `% MCap`** | $(\text{WALCL} - \text{TGA} - \text{ON RRP}) / \text{Total US MCap}$ | Federal Reserve H.4.1 via FRED (`WALCL`, `WTREGEN`, `RRPONTSYD`) |
| **Volatility Slope (`VIX / VIX3M`)** | 30-day `VIX` divided by 3-month `VIX3M`: `< 0.98x` = **Calm Slope — Contango** (near-term crash insurance is cheaper than 3-month, normal market); `0.98–1.05x` = **Flat / Watchful**; `>= 1.05x` = **Near-Term Stress — Backwardation** (traders paying up for immediate crash protection). | CBOE `^VIX` & `^VIX3M` (Prior Close) |
| **Options Climate (`VRP`)** | $\text{VRP} = \text{IV}_{\sim 30\text{D ATM}} - \text{RV}_{20\text{D}}$ using standard Call+Put average ATM IV nearest `30 DTE` (`14–45 DTE`); flags `VIX < 15` low-vol Vomma tail-convexity risk | Schwab OPRA `SPY` Chain (`Live OPRA` during RTH / `Prior Settlement` off-hours; `VIX` fallback explicitly labeled if offline) |
| **Daily Market Read (Top Narrative)** | Pure Layer-3 deterministic prose synthesis (`strategies/daily_market_read.py`) combining Surface Tape vs. Trend, Options/Credit/Macro Plumbing, and Structural Levels, Defensive Benchmarks & Screener Readout (strictly descriptive; zero portfolio allocation allotments, zero hardcoded figures, zero LLM calls) | Derived strictly from Sections 0–2 live inputs (educational regime diagnostics only) |

</details>

---

## Section 1: `SPY` Structural Levels & Regime Command Card (`$0`)

> **📡 Data Clocks:** **Equity/Macro Trend Gates:** `Prior Close 2026-12-30` · **OPRA Options/GEX:** `Live OPRA` (`LIVE RTH` — Regular Trading Hours (04:57 HST / 09:57 EST); live two-sided equity & OPRA quotes.)  
> *Computed directly from `models/tactical_dip_model.py` (completed-session bars) + `models/gex_engine.py` (Schwab OPRA chain).*

| `SPY` Spot & Regime | Structural Levels (`200D` / `100W`) | Regime Gates (`T1 / T2 / T3`) | `VIX` Peak De-Escalation | `SPY` Dealer GEX & OpEx | `SPY` `VRP` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **$729.61** *(Prior Close 2026-12-30)*<br>52W DD: `-6.3%` · `SCOUT_TOE_DIP_READY` | 200D: **$738.07** (`-1.1%`)<br>100W: **$675.33** (`+8.0%`) · Mid-Week (Wait Fri) | T1 (20%): 🟢 CLEAR<br>T2 (50%): 🟡 LOCKED · T3 (30%): 🟡 LOCKED | **🟢 CONFIRMED**<br>VIX/3M: `0.88x` · HY OAS: `351 bps` | Live Spot **$726.09** · ZGL: **$736.60** *(Live OPRA)*<br>Put $720.00 / Call $750.00 · OpEx `2027-01-15` | IV 13.2% (29D) vs RV 20.2% (`-7.1%`) |

### 🪙 Companion Macro Safety Strip: Gold (`100W` + `HYP-16`) & Cash T-Bill Ladder

| Gold (`GLD` / `100W SMA`) | `HYP-16` 2-Leg Secular Trap | Gold Gates (`Scout / Scale`) | `1M` T-Bill | `3M` (`13W`) T-Bill | `6M` T-Bill | State-Tax-Free HYSA Eq (`11%` State) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **$322.23** vs `$363.43` (🔴 Below 100W) | **🚨 ACTIVE (2013 Trap)** (`Gold/SPY` Below 100W) | 🔴 BELOW 100W / 🔴 BELOW 100W | `4.33%` | **`4.46%`** | `4.62%` | **`5.01%`** |

> **🧭 Regime & Plumbing Context:** ⚠️ **Dec/Jan Unpin Window** (Monthly OpEx `2027-01-15` · VIXOpEx `2027-01-20`) · CCC OAS `1,335 bps` / Yield `18.14%` · BAA10Y `157.0 bps` (Below 200D `158.8 bps`) · QQQ `-11.8%` · RV `27.4%` / IWM `-14.0%` · RV `18.7%`

<details markdown="1">
<summary>📘 <b>Section 1 Methodology & Provenance: SPY 20/50/30 Dip Gates, VIX De-Escalation, GEX v2, HYP-16 Gold & T-Bill TEY (Click to Expand)</b></summary>

| Rule / Model | Exact Derivation & Guardrail | Historical / Structural Anchor |
| :--- | :--- | :--- |
| **`SPY` `20 / 50 / 30` Dip Ladder** | `T1 (20% Scout)` requires `HY OAS < 400 bps`, `VIX/VIX3M < 1.05`, full volume (`>= 0.60x` 20D avg), and either `VIX` peak de-escalation (`< 30` & `>= 40%` off `>= 35` 60D peak) or weekly close defending `100W SMA`. `T2 (50% Core)` requires full-volume Friday weekly close reclaiming `200D SMA`. `T3 (30% Washout)` triggers on panic capitulation (`HY OAS >= 500 bps` or deep structural flush). | Prevents catching mid-week falling knives while forcing majority capital (`50%`) to wait for verified weekly trend reclaim. |
| **`SPY` Dealer GEX v2 (`models/gex_engine.py`)** | Uses strictly settled `OI > 0` standard 100-share contracts (`0–14` Tactical, `15–45` Structural, `46–120` Quarterly). During `LIVE RTH`, anchors GEX and `~30D` Call+Put average ATM IV to Schwab's live `underlyingPrice` (`Live OPRA`) while keeping `200D`/`100W`/volume dip gates anchored to the last completed session close (`Prior Close`). Evaluates aggregate Net Gamma across a hypothetical `±20%` spot grid; returns **`No Flip in Range`** (`None`) when strictly single-signed rather than fabricating a fake zero-gamma strike. | Positive dealer gamma (`+Γ`) dampens range; negative dealer gamma (`-Γ`) amplifies intraday swings. |
| **Gold `HYP-16` 2-Leg Trap** | Fires ONLY when BOTH `Gold < 100W SMA` AND `Gold/SPY < 100W MA` simultaneously. | 20Y Shadow audit (`HYP-16`) showed the 2-leg structural trap avoided prolonged 2013–2015 opportunity-cost decay without whipsawing bull cycles (dominated `DXY < 200W`). |
| **T-Bill Tax-Equivalent Yield** | U.S. Treasury interest is exempt from state & local income tax: $r_{\text{TEY}} = \frac{r_{\text{TBill}}}{1 - t_{\text{state}}}$ (illustrated above at `11.0%` Hawaii top marginal rate; adjust for your state bracket). | Comparing raw T-Bill yield directly to taxable bank HYSA APYs understates true after-tax T-Bill carry. |
| **Regime & Plumbing Context (`Dec/Jan Unpin`, `Fast 200D Break`, `CCC` & `BAA10Y`)** | Surfaces passive contextual tells already computed in `models/tactical_dip_model.py`: late-Nov through mid-Jan OpEx/collar unpinning windows, fast `> 5.5%` 5-day breaks below the `200D SMA`, ICE BofA `CCC` distressed tail OAS/yield, Moody's `BAA10Y` spread relative to its `200D SMA` (`Shadow HYP-11` passive read), and `QQQ`/`IWM` drawdowns & `20D RV`. | Keeps structural credit/dispersion stress and calendar compression visible alongside `SPY` gates without overriding the core `20/50/30` ladder. |

</details>

---

## Section 2: Screened Underlying Issuers — Support, Volatility & Fundamental Metrics (`$0`)

> **Dual-Lane Screen (`Rule 15` Downstream Consumer):** **Lane A (Fortress Compounders & Net-Cash Value):** `12` · **Lane B (Rate-Anchored Quality Leaders on Pullback, Floor `max(2.50%, 0.75 × 4.46% 13W T-Bill) = 3.34% (≤ 29.9x Owner FCF)`):** `10`  
> **Condition Flag Breakdown:** `🟢 12 In Zone · VRP > 0 · Liquid Opts` · `🟠 10 In Zone · Vol/Opts/Audit Flag` · `🟡 0 Above Zone` · `🚫 0 Earnings Window`

| Ticker | Condition Flag | Spot & Value Floor | Chart & Support Zone | Earnings & Window | Vol & Options Book | Smart Money (`$0`) | Structural Levels |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`SIG`** (`Lane A · 3A`)<br>*SIGNET JEWELERS LTD · -2.65%* | **🟢 IN ZONE · VRP > 0 · LIQUID OPTS** | **$90.23** *(ZG IV $129.55, +44%)*<br>OwnFCF `14.8%` · Pio `8/9` · Alt `3.3` | **-30.2%** off 52W · < 200D ($94.85)<br>Zone: $82.59–$94.85 *(100W $86.14)* | **Mar 18 (77d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`15 DTE`) | **IV 53.1% / RV 35.3% (`+17.9%` VRP)**<br>Liquid Opts (OI 2,734) · Live RTH | Form4 `-$863K` · `13D:1`<br>FINRA SI: `10.2%` (-8.0%) | ATR: T2 `$86.41` / T3 `$82.59`<br>Put/Call Wall `$80.00` / `$95.00` *(2nd tell)* |
| **`LRN`** (`Lane A · 3A`)<br>*Stride, Inc. · -0.08%* | **🟢 IN ZONE · VRP > 0 · LIQUID OPTS** | **$78.14** *(ZG IV $133.62, +71%)*<br>OwnFCF `14.7%` · Pio `7/9` · Alt `5.2` | **-24.6%** off 52W · < 200D ($85.32)<br>Zone: $73.68–$85.32 *(100W $104.83)* | **Jan 26 (26d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`15 DTE`) | **IV 36.9% / RV 24.7% (`+12.2%` VRP)**<br>Liquid Opts (OI 1,670) · Live RTH | Form4 `+$49.91M` (`7P`) · `13D:1`<br>FINRA SI: `19.2%` (+0.4%) | ATR: T2 `$75.91` / T3 `$73.68`<br>Put/Call Wall `$65.00` / `$85.00` *(2nd tell)* |
| **`PYPL`** (`Lane A · 3A`)<br>*PayPal Holdings, Inc. · -1.25%* | **🟢 IN ZONE · VRP > 0 · LIQUID OPTS** | **$55.14** *(ZG IV $68.36, +24%)*<br>OwnFCF `11.6%` · Pio `8/9` · Alt `1.9` | **-12.1%** off 52W · > 200D ($52.05)<br>Zone: $52.60–$68.36 *(100W $59.43)* | **Feb 02 (33d)** *(Confirmed)*<br>Clean Exp: Jan 29 (`29 DTE`) | **IV 29.0% / RV 24.9% (`+4.0%` VRP)**<br>Liquid Opts (OI 872) · Live RTH | Form4 `-$6.39M` (`1P`) · `13G:4`<br>FINRA SI: `3.8%` (+8.9%) | ATR: T2 `$53.87` / T3 `$52.60`<br>Put/Call Wall `$55.00` / `$60.00` *(2nd tell)* |
| **`ADBE`** (`Lane A · 3A`)<br>*ADOBE INC. · -0.15%* | **🟢 IN ZONE · VRP > 0 · LIQUID OPTS** | **$201.49** *(ZG IV $246.99, +23%)*<br>OwnFCF `10.9%` · Pio `7/9` · Alt `6.8` | **-43.3%** off 52W · < 200D ($239.65)<br>Zone: $189.19–$239.65 *(100W $306.45)* | **Mar 11 (70d)** *(Confirmed)*<br>Clean Exp: Jan 29 (`29 DTE`) | **IV 34.5% / RV 33.1% (`+1.5%` VRP)**<br>Liquid Opts (OI 621) · Live RTH | Form4 `-$48.78M` (`1P`) · `13G:5`<br>FINRA SI: `4.9%` (+7.6%) | ATR: T2 `$195.34` / T3 `$189.19`<br>Put/Call Wall `$190.00` / `$210.00` *(2nd tell)* |
| **`DECK`** (`Lane A · 3A`)<br>*DECKERS OUTDOOR CORP · -1.27%* | **🟢 IN ZONE · VRP > 0 · LIQUID OPTS** | **$72.52** *(ZG IV $91.09, +26%)*<br>OwnFCF `10.4%` · Pio `6/9` · Alt `7.6` | **-40.7%** off 52W · < 200D ($93.29)<br>Zone: $68.38–$91.09 *(100W $102.43)* | **Jan 28 (28d)** *(Confirmed)*<br>Clean Exp: Jan 22 (`22 DTE`) | **IV 37.7% / RV 35.4% (`+2.3%` VRP)**<br>Liquid Opts (OI 441) · Live RTH | Form4 `-$1.05M` · `13G:5`<br>FINRA SI: `6.5%` (-10.0%) | ATR: T2 `$70.45` / T3 `$68.38`<br>Put/Call Wall `$70.00` / `$85.00` *(2nd tell)* |
| **`INTU`** (`Lane A · 3A`)<br>*INTUIT INC. · +0.19%* | **🟢 IN ZONE · VRP > 0 · LIQUID OPTS** | **$276.23** *(ZG IV $290.57, +5%)*<br>OwnFCF `9.7%` · Pio `7/9` · Alt `4.6` | **-59.0%** off 52W · < 200D ($328.65)<br>Zone: $260.85–$290.57 *(100W $507.01)* | **Feb 25 (56d)** *(Confirmed)*<br>Clean Exp: Jan 29 (`29 DTE`) | **IV 40.8% / RV 22.0% (`+18.8%` VRP)**<br>Liquid Opts (OI 643) · Live RTH | Form4 `-$130.10M` (`1P`) · `13G:2`<br>FINRA SI: `3.3%` (+9.5%) | ATR: T2 `$268.54` / T3 `$260.85`<br>Put/Call Wall `$250.00` / `$290.00` *(2nd tell)* |
| **`BKNG`** (`Lane B`)<br>*Booking Holdings Inc. · -0.95%* | **🟢 IN ZONE · VRP > 0 · LIQUID OPTS** | **$145.38** *(ZG IV $135.20, -7%)*<br>FCF* `8.5%` · Pio `NR` · Alt `6.2` | **-34.1%** off 52W · < 200D ($171.14)<br>Zone: $136.32–$171.14 *(100W $190.03)* | **Feb 24 (55d)** *(Confirmed)*<br>Clean Exp: Jan 29 (`29 DTE`) | **IV 34.4% / RV 31.5% (`+2.8%` VRP)**<br>Liquid Opts (OI 822) · Live RTH | Form4 `-$52.11M` · `13G:2`<br>FINRA SI: `2.1%` (-3.2%) | ATR: T2 `$140.85` / T3 `$136.32`<br>Put/Call Wall `$140.00` / `$154.00` *(2nd tell)* |
| **`CTSH`** (`Lane B`)<br>*COGNIZANT TECHNOLOGY SOLUT… · +0.59%* | **🟢 IN ZONE · VRP > 0 · LIQUID OPTS** | **$61.38** *(ZG IV $54.04, -12%)*<br>OwnFCF `7.9%` · Pio `7/9` · Alt `5.2` | **-29.5%** off 52W · > 200D ($56.99)<br>Zone: $58.06–$73.98 *(100W $67.79)* | **Feb 03 (34d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`15 DTE`) | **IV 39.4% / RV 26.7% (`+12.7%` VRP)**<br>Liquid Opts (OI 11,885) · Live RTH | Form4 `-$3.41M` (`1P`) · `13G:6`<br>FINRA SI: `5.8%` (-5.1%) | ATR: T2 `$59.72` / T3 `$58.06`<br>Put/Call Wall `$60.00` / `$62.50` *(2nd tell)* |
| **`LII`** (`Lane B`)<br>*LENNOX INTERNATIONAL INC · -3.08%* | **🟢 IN ZONE · VRP > 0 · LIQUID OPTS** | **$332.04** *(ZG IV $211.44, -36%)*<br>OwnFCF `7.2%` · Pio `5/9` · Alt `5.8` | **-43.5%** off 52W · < 200D ($435.61)<br>Zone: $313.90–$435.61 *(100W $501.04)* | **Feb 03 (34d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`15 DTE`) | **IV 36.0% / RV 31.5% (`+4.5%` VRP)**<br>Liquid Opts (OI 274) · Live RTH | Form4 `-$1.47M` · `13G:5`<br>FINRA SI: `5.7%` (-19.9%) | ATR: T2 `$322.97` / T3 `$313.90`<br>GEX omitted *(OI 1,104)* |
| **`WSM`** (`Lane B`)<br>*WILLIAMS SONOMA INC · -1.56%* | **🟢 IN ZONE · VRP > 0 · LIQUID OPTS** | **$170.51** *(ZG IV $110.78, -35%)*<br>OwnFCF `5.9%` · Pio `4/9` · Alt `6.5` | **-37.9%** off 52W · < 200D ($215.83)<br>Zone: $159.35–$215.83 *(100W $196.75)* | **Mar 17 (76d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`15 DTE`) | **IV 37.6% / RV 27.7% (`+9.9%` VRP)**<br>Liquid Opts (OI 968) · Live RTH | Form4 `-$53.35M` · `13G:7`<br>FINRA SI: `4.9%` (-4.9%) | ATR: T2 `$164.93` / T3 `$159.35`<br>GEX omitted *(OI 5,805)* |
| **`CMI`** (`Lane B`)<br>*CUMMINS INC · -0.95%* | **🟢 IN ZONE · VRP > 0 · LIQUID OPTS** | **$442.02** *(ZG IV $251.99, -43%)*<br>OwnFCF `5.7%` · Pio `NR` · Alt `4.4` | **-40.1%** off 52W · < 200D ($575.51)<br>Zone: $422.04–$575.51 *(100W $480.50)* | **Feb 04 (35d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`15 DTE`) | **IV 32.0% / RV 28.8% (`+3.1%` VRP)**<br>Liquid Opts (OI 1,377) · Live RTH | Form4 `-$27.65M` (`1P`) · `13G:5`<br>FINRA SI: `3.1%` (-1.3%) | ATR: T2 `$432.03` / T3 `$422.04`<br>GEX omitted *(OI 2,745)* |
| **`NXT`** (`Lane B`)<br>*Nextpower Inc. · -0.98%* | **🟢 IN ZONE · VRP > 0 · LIQUID OPTS** | **$75.39** *(ZG IV $41.07, -46%)*<br>OwnFCF `4.0%` · Pio `3/9` · Alt `4.7` | **-53.8%** off 52W · < 200D ($100.33)<br>Zone: $69.39–$100.33 *(100W $84.31)* | **Jan 27 (27d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`15 DTE`) | **IV 59.1% / RV 41.4% (`+17.7%` VRP)**<br>Liquid Opts (OI 10,465) · Live RTH | Form4 `-$48.54M` · `13G:8`<br>FINRA SI: `7.6%` (+4.6%) | ATR: T2 `$72.39` / T3 `$69.39`<br>Put/Call Wall `$70.00` / `$90.00` *(2nd tell)* |
| **`M`** (`Lane A · 3A`)<br>*Macy's, Inc. · -1.07%* | **🟠 IN ZONE · VRP < 0** | **$17.18** *(ZG IV $42.51, +147%)*<br>OwnFCF `30.2%` · Pio `7/9` · Alt `2.6` | **-35.4%** off 52W · < 200D ($21.91)<br>Zone: $15.90–$21.91 *(100W $18.60)* | **Mar 17 (76d)** *(Confirmed)*<br>Clean Exp: Jan 29 (`29 DTE`) | **IV 39.5% / RV 69.4% (`-29.9%` VRP)**<br>Liquid Opts (OI 329) · Live RTH | Form4 `-$4.34M` · `13G:6`<br>FINRA SI: `12.8%` (-1.3%) | ATR: T2 `$16.54` / T3 `$15.90`<br>Put/Call Wall `$17.00` / `$18.00` *(2nd tell)* |
| **`STRT`** (`Lane A · 3B`)<br>*STRATTEC SECURITY CORP · 0.00%* | **🟠 IN ZONE · THIN/NO OPTS** | **$56.30** *(ZG IV $127.69, +127%)*<br>OwnFCF `15.7%` · Pio `9/9` · Alt `4.6` | **-39.5%** off 52W · < 200D ($72.02)<br>Zone: $53.24–$72.02 *(100W $66.79)* | **Feb 04 (35d)** *(Confirmed)*<br>No Listed Opts | **IV NR / RV 38.3% (`NR` VRP)**<br>No Listed Opts · Live RTH | Form4 `+$286K` (`3P`) · `13D:1`<br>FINRA SI: `7.7%` (+3.8%) | ATR: T2 `$54.77` / T3 `$53.24`<br>No Listed Opts |
| **`UEIC`** (`Lane A · 3B`)<br>*UNIVERSAL ELECTRONICS INC · -1.17%* | **🟠 IN ZONE · THIN/NO OPTS** | **$4.64** *(ZG IV $6.96, +50%)*<br>OwnFCF `11.2%` · Pio `8/9` · Alt `2.9` | **-34.5%** off 52W · < 200D ($4.71)<br>Zone: $4.08–$4.71 *(100W $5.00)* | **Mar 11 (70d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`15 DTE`) | **IV 67.6% / RV 59.7% (`+7.9%` VRP)**<br>Thin Opts (OI 0) · Live RTH | Form4 `-$5.48M` · `13D:3`<br>FINRA SI: `1.3%` (-1.9%) | ATR: T2 `$4.36` / T3 `$4.08`<br>GEX omitted *(OI 4)* |
| **`DFIN`** (`Lane A · 3A`)<br>*Donnelley Financial Soluti… · -1.38%* | **🟠 IN ZONE · THIN/NO OPTS** | **$57.01** *(ZG IV $63.40, +11%)*<br>OwnFCF `10.4%` · Pio `6/9` · Alt `5.1` | **-20.9%** off 52W · > 200D ($50.32)<br>Zone: $51.10–$61.23 *(100W $51.10)* | **Feb 17 (48d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`15 DTE`) | **IV 48.2% / RV 31.4% (`+16.8%` VRP)**<br>Thin Opts (OI 10) · Live RTH | Form4 `-$12.96M` (`3P`) · `13G:5`<br>FINRA SI: `5.2%` (+81.3%) | ATR: T2 `$55.12` / T3 `$53.23`<br>GEX omitted *(OI 34)* |
| **`CRUS`** (`Lane A · 3A`)<br>*CIRRUS LOGIC, INC. · -0.71%* | **🟠 IN ZONE · VRP < 0** | **$104.74** *(ZG IV $114.20, +9%)*<br>OwnFCF `8.6%` · Pio `8/9` · Alt `10.3` | **-42.0%** off 52W · < 200D ($134.07)<br>Zone: $99.54–$114.20 *(100W $122.13)* | **Feb 02 (33d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`15 DTE`) | **IV 33.2% / RV 39.4% (`-6.2%` VRP)**<br>Thin Opts (OI 49) · Live RTH | Form4 `-$12.70M` · `13G:3`<br>FINRA SI: `7.4%` (+6.1%) | ATR: T2 `$102.14` / T3 `$99.54`<br>GEX omitted *(OI 731)* |
| **`EGAN`** (`Lane A · 3B`)<br>*EGAIN Corp · +0.43%* | **🟠 IN ZONE · THIN/NO OPTS** | **$4.63** *(ZG IV $6.79, +47%)*<br>OwnFCF `7.7%` · Pio `8/9` · Alt `-0.4` | **-59.8%** off 52W · < 200D ($6.58)<br>Zone: $4.21–$6.58 *(100W $7.36)* | **Feb 02 (33d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`15 DTE`) | **IV 237.6% / RV 60.3% (`+177.3%` VRP)**<br>Thin Opts (OI 0) · Live RTH | Form4 `-$240K` · `13G:1`<br>FINRA SI: `4.9%` (-1.7%) | ATR: T2 `$4.42` / T3 `$4.21`<br>GEX omitted *(OI 21)* |
| **`WSO`** (`Lane B`)<br>*WATSCO INC · -3.12%* | **🟠 IN ZONE · THIN/NO OPTS** | **$266.89** *(ZG IV $186.63, -30%)*<br>OwnFCF `6.1%` · Pio `5/9` · Alt `6.6` | **-41.9%** off 52W · < 200D ($346.05)<br>Zone: $249.45–$346.05 *(100W $389.62)* | **Feb 16 (47d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`15 DTE`) | **IV 42.9% / RV 31.8% (`+11.0%` VRP)**<br>Thin Opts (OI 99) · Live RTH | Form4 `-$2.97M` · `13G:7`<br>FINRA SI: `NR` | ATR: T2 `$258.17` / T3 `$249.45`<br>GEX omitted *(OI 553)* |
| **`FIX`** (`Lane B`)<br>*COMFORT SYSTEMS USA INC · -1.32%* | **🟠 IN ZONE · 🔬 VERIFY 10-K** | **$1,159.04** *(ZG IV $834.27, -28%)*<br>OwnFCF `5.9%` · Pio `7/9` · Alt `5.4` `🔬` | **-44.1%** off 52W · < 200D ($1,575.90)<br>Zone: $1,077.80–$1,575.90 *(100W $1,084.58)* | **Feb 18 (49d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`15 DTE`) | **IV 52.2% / RV 48.4% (`+3.8%` VRP)**<br>Liquid Opts (OI 1,421) · Live RTH | Form4 `-$43K` · `13G:7`<br>FINRA SI: `3.9%` (+28.3%) | ATR: T2 `$1,118.42` / T3 `$1,077.80`<br>GEX omitted *(OI 3,464)* |
| **`ON`** (`Lane B`)<br>*ON SEMICONDUCTOR CORP · -1.40%* | **🟠 IN ZONE · VRP < 0** | **$65.59** *(ZG IV $42.20, -36%)*<br>OwnFCF `5.8%` · Pio `4/9` · Alt `4.5` | **-51.4%** off 52W · < 200D ($83.05)<br>Zone: $59.31–$83.05 *(100W $64.38)* | **Feb 08 (39d)** *(Confirmed)*<br>Clean Exp: Jan 29 (`29 DTE`) | **IV 56.0% / RV 64.8% (`-8.7%` VRP)**<br>Liquid Opts (OI 422) · Live RTH | Form4 `-$19.28M` · `13G:5`<br>FINRA SI: `7.3%` (-2.3%) | ATR: T2 `$62.45` / T3 `$59.31`<br>Put/Call Wall `$65.00` / `$75.00` *(2nd tell)* |
| **`VRT`** (`Lane B`)<br>*Vertiv Holdings Co · -1.72%* | **🟠 IN ZONE · 🔬 VERIFY 10-K** | **$177.47** *(ZG IV $92.23, -48%)*<br>OwnFCF `4.5%` · Pio `5/9` · Alt `5.0` `🔬` | **-53.3%** off 52W · < 200D ($263.49)<br>Zone: $159.95–$263.49 *(100W $192.79)* | **Feb 10 (41d)** *(Confirmed)*<br>Clean Exp: Jan 29 (`29 DTE`) | **IV 57.0% / RV 69.8% (`-12.8%` VRP)**<br>Liquid Opts (OI 932) · Live RTH | Form4 `-$130.29M` · `13G:4`<br>FINRA SI: `4.1%` (+27.8%) | ATR: T2 `$168.71` / T3 `$159.95`<br>Put/Call Wall `$160.00` / `$200.00` *(2nd tell)* |

<details markdown="1">
<summary>🔍 <b>Comprehensive Per-Ticker Audit Table (22 Screened Issuers: SSR Archive, ROIC, SBC, Debt/FCF, ATR Levels, Ex-Div, Smart Money & Secondary GEX — Click to Expand)</b></summary>

> **Single-Stock Archive:** Existing per-ticker executive cards remain archived at [🗂️ Single Stock Directory](https://bobmahalo.github.io/Single-Stock-Scan/) (linked inline via `[SSR]` below where an archive card exists).  
> **Secondary Single-Stock GEX Disclaimer:** Put/Call Walls are displayed strictly for liquid high-OI chains (`wall OI >= 500`, `structural OI >= 2,000`) as a secondary microstructure tell. In single stocks, customer call buying and institutional put selling can invert Naive OI dealer gamma polarity.

| Ticker & Lane | ROIC (`5Y` / `TTM`) | SBC `% OCF` | Debt / FCF | OwnFCF vs. 13W T-Bill | `T1 / T2 / T3` ATR Levels | `30d ADDV` (`2%` Ref) | Ex-Div & Yield | Form 4 / 13D / FINRA SI Detail | 13F & Secondary GEX |
| :--- | :---: | :---: | :---: | :---: | :--- | :---: | :---: | :--- | :--- |
| **`SIG`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/SIG.html) | `29.0%` *(5Y)* | `4.0%` | `1.7Y` | `+10.39%` | T1 $90.23 · T2 $86.41 · T3 $82.59 | $107.25M (`$2.14M`) | Jan 22 (`1.50%`) | Form4 `-$863K` · SCHEDULE 13G/A (2026-11-16) · SI `10.2%` · DTC `3.3d` *(2-pt NYSE)* | Put `$80.00` / Call `$95.00` (OI `15,526`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`LRN`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/LRN.html) | `16.5%` *(5Y)* | `4.5%` | Net Cash | `+10.21%` | T1 $78.14 · T2 $75.91 · T3 $73.68 | $59.77M (`$1.20M`) | `NR` | Form4 `+$49.91M` (`7P`) · SCHEDULE 13D (2026-11-10) · SI `19.2%` · DTC `11.2d` *(2-pt NYSE)* | Put `$65.00` / Call `$85.00` (OI `6,391`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`PYPL`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/PYPL.html) | `20.9%` *(5Y)* | `13.8%` | `0.6Y` | `+7.16%` | T1 $55.14 · T2 $53.87 · T3 $52.60 | $515.63M (`$10.31M`) | Mar 04 (`0.99%`) | Form4 `-$6.39M` (`1P`) · SCHEDULE 13G/A (2026-07-29) · SI `3.8%` · DTC `3.5d` · Streak `1` | Put `$55.00` / Call `$60.00` (OI `166,372`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`ADBE`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/ADBE.html) | `58.2%` *(5Y)* | `19.2%` | `0.1Y` | `+6.41%` | T1 $201.49 · T2 $195.34 · T3 $189.19 | $1.09B (`$21.82M`) | `NR` | Form4 `-$48.78M` (`1P`) · SCHEDULE 13G (2026-08-07) · SI `4.9%` · DTC `3.0d` · Streak `1` | Put `$190.00` / Call `$210.00` (OI `45,906`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`DECK`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/DECK.html) | `84.0%` *(5Y)* | `4.1%` | Net Cash | `+5.94%` | T1 $72.52 · T2 $70.45 · T3 $68.38 | $324.13M (`$6.48M`) | `NR` | Form4 `-$1.05M` · SCHEDULE 13G (2026-11-13) · SI `6.5%` · DTC `1.9d` *(2-pt NYSE)* | Put `$70.00` / Call `$85.00` (OI `14,889`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`INTU`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/INTU.html) | `14.5%` *(5Y)* | `21.7%` | `0.4Y` | `+5.20%` | T1 $276.23 · T2 $268.54 · T3 $260.85 | $1.08B (`$21.68M`) | Jan 08 (`1.99%`) | Form4 `-$130.10M` (`1P`) · SCHEDULE 13G (2026-04-30) · SI `3.3%` · DTC `2.4d` · Streak `1` | Put `$250.00` / Call `$290.00` (OI `23,439`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`BKNG`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/BKNG.html) | `87.5%` *(5Y)* | `NR` *(unadj. FCF*)* | `0.5Y` | `+4.08%` | T1 $145.38 · T2 $140.85 · T3 $136.32 | $946.81M (`$18.94M`) | Mar 11 (`1.13%`) | Form4 `-$52.11M` · SCHEDULE 13G (2026-04-29) · SI `2.1%` · DTC `2.4d` · Streak `0` | Put `$140.00` / Call `$154.00` (OI `36,838`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`CTSH`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/CTSH.html) | `18.8%` *(5Y)* | `7.2%` | `0.3Y` | `+3.45%` | T1 $61.38 · T2 $59.72 · T3 $58.06 | $318.63M (`$6.37M`) | Feb 16 (`2.15%`) | Form4 `-$3.41M` (`1P`) · SCHEDULE 13G/A (2026-11-10) · SI `5.8%` · DTC `5.7d` · Streak `0` | Put `$60.00` / Call `$62.50` (OI `21,399`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`LII`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/LII.html) | `95.9%` *(5Y)* | `2.4%` | `2.4Y` | `+2.69%` | T1 $332.04 · T2 $322.97 · T3 $313.90 | $260.11M (`$5.20M`) | Dec 31 (`1.54%`) | Form4 `-$1.47M` · SCHEDULE 13G/A (2026-11-16) · SI `5.7%` · DTC `2.3d` *(2-pt NYSE)* | GEX omitted (OI `1,104`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`WSM`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/WSM.html) | `42.1%` *(5Y)* | `8.1%` | `0.4Y` | `+1.47%` | T1 $170.51 · T2 $164.93 · T3 $159.35 | $318.88M (`$6.38M`) | Jan 15 (`1.74%`) | Form4 `-$53.35M` · SCHEDULE 13G (2026-08-07) · SI `4.9%` · DTC `3.5d` *(2-pt NYSE)* | GEX omitted (OI `5,805`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`CMI`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/CMI.html) | `19.2%` *(5Y)* | `NR` *(5Y med)* | `1.3Y` | `+1.19%` | T1 $442.02 · T2 $432.03 · T3 $422.04 | $605.93M (`$12.12M`) | Feb 22 (`1.94%`) | Form4 `-$27.65M` (`1P`) · SCHEDULE 13G (2026-11-10) · SI `3.1%` · DTC `2.8d` *(2-pt NYSE)* | GEX omitted (OI `2,745`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`NXT`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/NXT.html) | `59.2%` *(5Y)* | `NR` *(5Y med)* | Net Cash | `-0.45%` | T1 $75.39 · T2 $72.39 · T3 $69.39 | $184.56M (`$3.69M`) | `NR` | Form4 `-$48.54M` · SCHEDULE 13G/A (2026-11-05) · SI `7.6%` · DTC `6.3d` · Streak `6` | Put `$70.00` / Call `$90.00` (OI `20,120`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`M`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/M.html) | `10.6%` *(5Y)* | `3.6%` | `3.1Y` | `+25.75%` | T1 $17.18 · T2 $16.54 · T3 $15.90 | $178.74M (`$3.57M`) | Mar 15 (`4.29%`) | Form4 `-$4.34M` · SCHEDULE 13G/A (2026-07-31) · SI `12.8%` · DTC `3.6d` *(2-pt NYSE)* | Put `$17.00` / Call `$18.00` (OI `123,275`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`STRT`** (Lane A · 3B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/STRT.html) | `7.5%` *(5Y)* | `7.1%` | Net Cash | `+11.19%` | T1 $56.30 · T2 $54.77 · T3 $53.24 | $3.07M (`$61K`) | `NR` | Form4 `+$286K` (`3P`) · SCHEDULE 13G/A (2026-12-04) · SI `7.7%` · DTC `5.7d` · Streak `2` | GEX omitted (OI `0`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`UEIC`** (Lane A · 3B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/UEIC.html) | `-3.4%` *(5Y)* | `18.6%` | Net Cash | `+6.73%` | T1 $4.64 · T2 $4.36 · T3 $4.08 | $474K (`$9K`) | `NR` | Form4 `-$5.48M` · SCHEDULE 13D/A (2026-11-18) · SI `1.3%` · DTC `1.9d` · Streak `0` | GEX omitted (OI `4`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`DFIN`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/DFIN.html) | `19.9%` *(5Y)* | `15.1%` | `0.6Y` | `+5.96%` | T1 $57.01 · T2 $55.12 · T3 $53.23 | $17.68M (`$354K`) | `NR` | Form4 `-$12.96M` (`3P`) · SCHEDULE 13G (2026-10-30) · SI `5.2%` · DTC `4.7d` *(2-pt NYSE)* | GEX omitted (OI `34`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`CRUS`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/CRUS.html) | `19.7%` *(5Y)* | `14.2%` | Net Cash | `+4.10%` | T1 $104.74 · T2 $102.14 · T3 $99.54 | $72.20M (`$1.44M`) | `NR` | Form4 `-$12.70M` · SCHEDULE 13G (2026-04-29) · SI `7.4%` · DTC `5.1d` · Streak `1` | GEX omitted (OI `731`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`EGAN`** (Lane A · 3B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/EGAN.html) | `34.3%` *(5Y)* | `24.8%` | Net Cash | `+3.22%` | T1 $4.63 · T2 $4.42 · T3 $4.21 | $982K (`$20K`) | `NR` | Form4 `-$240K` · SCHEDULE 13G/A (2026-03-26) · SI `4.9%` · DTC `6.0d` · Streak `0` | GEX omitted (OI `21`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`WSO`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/WSO.html) | `26.9%` *(5Y)* | `4.9%` | `0.0Y` | `+1.68%` | T1 $266.89 · T2 $258.17 · T3 $249.45 | $188.20M (`$3.76M`) | Jan 19 (`4.66%`) | Form4 `-$2.97M` · SCHEDULE 13G/A (2026-05-14) · SI `NR` | GEX omitted (OI `553`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`FIX`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/FIX.html) | `19.2%` *(5Y)* | `1.2%` | Net Cash | `+1.47%` | T1 $1,159.04 · T2 $1,118.42 · T3 $1,077.80 | $523.90M (`$10.48M`) | Feb 12 (`0.34%`) | Form4 `-$43K` · SCHEDULE 13G/A (2026-05-06) · SI `3.9%` · DTC `2.7d` *(2-pt NYSE)* | GEX omitted (OI `3,464`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`ON`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/ON.html) | `17.8%` *(5Y)* | `8.4%` | `0.2Y` | `+1.29%` | T1 $65.59 · T2 $62.45 · T3 $59.31 | $598.00M (`$11.96M`) | `NR` | Form4 `-$19.28M` · SCHEDULE 13G/A (2026-10-07) · SI `7.3%` · DTC `3.3d` · Streak `0` | Put `$65.00` / Call `$75.00` (OI `47,276`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`VRT`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/VRT.html) | `17.3%` *(5Y)* | `1.6%` | Net Cash | `+0.06%` | T1 $177.47 · T2 $168.71 · T3 $159.95 | $1.01B (`$20.29M`) | Feb 24 (`0.22%`) | Form4 `-$130.29M` · SCHEDULE 13G/A (2026-10-27) · SI `4.1%` · DTC `2.6d` *(2-pt NYSE)* | Put `$160.00` / Call `$200.00` (OI `76,563`) · V2.1 DERA bulk 13F NEW/EXITS queued |

</details>

<details markdown="1">
<summary>📘 <b>Section 2 Methodology & Provenance: Lane A/B Math, Rate-Anchored Floor, Objective Condition Flags & Structural Levels (Click to Expand)</b></summary>

$$\text{Owner FCF} = \text{FCF}_{\text{TTM}} - \text{SBC}_{\text{TTM}}, \qquad \text{Lane B Floor} = \max\!\left(2.50\%,\; 0.75 \times r_{13\text{W T-Bill}}\right)$$

| Pillar | Objective Definition & Formula | Data Origin & Caveats |
| :--- | :--- | :--- |
| **Lane A (Fortress Value)** | Direct downstream consumer of `strategies/sequenced_stock_engines.py` (`Engine 3A` Core Durable Compounders + `Engine 3B` Cash-Flow-Confirmed Net-Cash Value; all qualifying survivors included without clipping). Requires period-locked `A = A` SEC XBRL flows (`0` stale-FY backfills), multi-year ROIC/FCF persistence, and Zero-Growth Owner IV coverage. | SEC EDGAR CompanyFacts / DERA Statement Ledger (`master_universe.sqlite`) |
| **Lane B (Rate-Anchored Leaders)** | Operating companies (`Is_Financial_Or_REIT = 0`), `MCap >= $10B`, price-invariant split-verified (`VER-1`: `SEC Shares × Nasdaq Price` vs. `Nasdaq MCap` within `15%`, so mid-week price drops never falsely quarantine clean companies), live-priced `Owner FCF Yield = Owner FCF_TTM / (SEC Shares × Live Spot) >= 3.34%` (`max(2.50%, 0.75 × 4.46% 13W T-Bill) = 3.34% (≤ 29.9x Owner FCF)`), `ROIC >= 15%` (`5Y` median primary; `TTM` fallback tagged), `SBC <= 25% OCF` (unreported SBC explicitly flagged `FCF*`), `Altman Z >= 1.81` or Net Cash, `Debt/FCF <= 3.5Y` or Net Cash, pulled back `>= 15%` off 52W high OR `< 200D SMA`. Missing secondary composites (`Piotroski = NR`) remain visible as `NR` rather than silently hiding qualifying leaders. | Adapts dynamically to live share prices and the canonical `3M` U.S. Treasury Bill rate with zero hardcoded P/E multiples. |
| **4-State Condition Flags** | Purely objective state classification (zero trade recommendations): `🟢 IN ZONE · VRP > 0 · LIQUID OPTS` indicates spot inside structural zone + confirmed earnings outside a clean `14–45 DTE` window + `VRP > 0` (horizon-matched `~30D` / clean-expiry standard Call+Put average ATM IV minus `20D RV`) + settled OTM Put OI (`>= 250` on clean expiry or `>= 500` in window) + zero `🔬` outlier flags; `🟠 IN ZONE · VRP < 0` / `VRP ≤ 0` / `THIN/NO OPTS` / `🔬 VERIFY 10-K` marks which secondary condition is unmet; `🟡 ABOVE ZONE ($X)` marks spot above the zone ceiling; `🚫 EARNINGS WINDOW` fails closed on imminent (`<= 14d`), in-window, or unconfirmed earnings. Support Zone ceiling anchors to the tightest overhead support/value level (`min` of qualifying ceilings `>= spot`). | Multi-source `$0` Earnings Cascade: Nasdaq Summary → `yfinance` → unconfirmed SEC `8-K` Item `2.02` cadence. |
| **Options Book & Structural Levels** | Morning Briefing V2 reports chain-level facts only (zero strike selection or order directives). Excludes non-standard corporate-action deliverables (`multiplier != 100` / adjusted roots), computes `VRP` from standard Call+Put average ATM IV on the clean pre-earnings `14–45 DTE` expiry (nearest `30 DTE`, never `2–4 DTE` front-week noise), distinguishes **`No Listed Opts`** (live Schwab response with `0` listed contracts) from **`Chain Offline`** (feed unavailable), and pairs `14D` ATR reference levels (`T2 = Spot − 1×ATR`, `T3 = Spot − 2×ATR`) with liquid high-OI Put/Call Walls (`wall OI >= 500`, `structural OI >= 2,000`) as a secondary tell. | Schwab OPRA API (`models/option_contract_utils.py`). |
| **Smart Money (`$0`) & Lags** | `Form 4` (2-business-day filing window), `SEC 13D/13G` (5-business-day activist threshold, scanned across both local stock vaults and bulk `submissions.zip`), and bi-monthly settled `FINRA Short Interest` (`~10-day` settlement publication lag; Nasdaq full history + `$0` Yahoo FINRA fallback for NYSE issuers, distinct from noisy daily Reg SHO short volume). Quarterly SEC DERA bulk `13F NEW/EXITS` (45-day lag) is queued for `V2.1`. | SEC EDGAR Submissions + OpenInsider + Nasdaq/FINRA Short Interest Feeds. |

</details>

---

## Section 3: Data Integrity, Miracles & Quarantine Log

> **🛡️ Integrity Stamp:** `6` Feeds Verified · **`184` Auto-Quarantined** · **`2` Miracle Checks** · Generated `2026-12-31 04:57 HST · 09:57 EST · 14:57 UTC`

<details markdown="1">
<summary>🔬 <b>Open Full Data Integrity, Auto-Quarantine (184), Miracle Audit (2) & Source Provenance Log (Click to Expand)</b></summary>

### 🚫 `VER-1` Split & Market-Cap Auto-Quarantines (`25` largest of `166` shown)

| Ticker | Company | Gate / Rule | Exact Exclusion Reason |
| :--- | :--- | :--- | :--- |
| **`WMB`** | WILLIAMS COMPANIES, INC. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 2.08x (51.8% > 15% tolerance; SEC $90.56B vs. Nasdaq $188.04B; probable post-filing forward split / share lag) |
| **`SNDK`** | Sandisk Corp | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 9.00x (88.9% > 15% tolerance; SEC $12.17B vs. Nasdaq $109.56B; probable post-filing forward split / share lag) |
| **`CVNA`** | CARVANA CO. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.49x (32.9% > 15% tolerance; SEC $57.73B vs. Nasdaq $86.08B; probable post-filing forward split / share lag) |
| **`KMB`** | KIMBERLY CLARK CORP | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.85x (45.8% > 15% tolerance; SEC $33.18B vs. Nasdaq $61.22B; probable post-filing forward split / share lag) |
| **`ONC`** | BeOne Medicines Ltd. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 13.00x (1200.0% > 15% tolerance; SEC $676.63B vs. Nasdaq $52.05B; probable reverse split / share overhang) |
| **`SYY`** | SYSCO CORP | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.19x (15.7% > 15% tolerance; SEC $38.59B vs. Nasdaq $45.77B; probable post-filing forward split / share lag) |
| **`TKO`** | TKO Group Holdings, Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 2.54x (60.7% > 15% tolerance; SEC $16.64B vs. Nasdaq $42.31B; probable post-filing forward split / share lag) |
| **`FOXA`** | Fox Corp | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.32x (24.4% > 15% tolerance; SEC $31.75B vs. Nasdaq $42.01B; probable post-filing forward split / share lag) |
| **`SKYD`** | Skydance Corp | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 4.48x (77.7% > 15% tolerance; SEC $9.15B vs. Nasdaq $41.01B; probable post-filing forward split / share lag) |
| **`SYM`** | Symbotic Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 5.05x (80.2% > 15% tolerance; SEC $4.23B vs. Nasdaq $21.37B; probable post-filing forward split / share lag) |
| **`QNT`** | Quantinuum Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 7.22x (86.2% > 15% tolerance; SEC $2.19B vs. Nasdaq $15.83B; probable post-filing forward split / share lag) |
| **`VNOM`** | Viper Energy, Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.86x (46.2% > 15% tolerance; SEC $7.74B vs. Nasdaq $14.39B; probable post-filing forward split / share lag) |
| **`SITM`** | SITIME Corp | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 3.00x (66.7% > 15% tolerance; SEC $4.57B vs. Nasdaq $13.70B; probable post-filing forward split / share lag) |
| **`RIG`** | Transocean Ltd. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.95x (48.6% > 15% tolerance; SEC $5.18B vs. Nasdaq $10.09B; probable post-filing forward split / share lag) |
| **`ASTS`** | AST SpaceMobile, Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.33x (25.0% > 15% tolerance; SEC $7.56B vs. Nasdaq $10.08B; probable post-filing forward split / share lag) |
| **`KNTK`** | Kinetik Holdings Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 2.00x (50.1% > 15% tolerance; SEC $4.82B vs. Nasdaq $9.66B; probable post-filing forward split / share lag) |
| **`SUPN`** | Supernus, Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.76x (43.2% > 15% tolerance; SEC $3.93B vs. Nasdaq $6.91B; probable post-filing forward split / share lag) |
| **`CWEN`** | Clearway Energy, Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 5.86x (82.9% > 15% tolerance; SEC $1.14B vs. Nasdaq $6.67B; probable post-filing forward split / share lag) |
| **`MWH`** | SOLV Energy, Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.53x (34.8% > 15% tolerance; SEC $3.83B vs. Nasdaq $5.87B; probable post-filing forward split / share lag) |
| **`BROS`** | Dutch Bros Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.26x (20.9% > 15% tolerance; SEC $4.44B vs. Nasdaq $5.61B; probable post-filing forward split / share lag) |
| **`ANDG`** | Andersen Group Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 7.03x (85.8% > 15% tolerance; SEC $0.78B vs. Nasdaq $5.48B; probable post-filing forward split / share lag) |
| **`RRR`** | Red Rock Resorts, Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.82x (45.0% > 15% tolerance; SEC $2.74B vs. Nasdaq $4.98B; probable post-filing forward split / share lag) |
| **`EE`** | Excelerate Energy, Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 3.50x (71.4% > 15% tolerance; SEC $1.42B vs. Nasdaq $4.97B; probable post-filing forward split / share lag) |
| **`LGN`** | Legence Corp. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.39x (28.3% > 15% tolerance; SEC $2.94B vs. Nasdaq $4.10B; probable post-filing forward split / share lag) |
| **`WBI`** | WaterBridge Infrastructure LLC | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 2.23x (55.1% > 15% tolerance; SEC $1.84B vs. Nasdaq $4.09B; probable post-filing forward split / share lag) |

*(141 additional smaller-cap `VER-1` split/share-lag rows auto-quarantined across the operating universe.)*

### 🧾 `VER-2` Missing Core GAAP (`= NR`) & `VER-3` Fail-Closed Earnings Locks (`18` of `18` shown)

| Ticker | Company | Gate / Rule | Exact Exclusion Reason |
| :--- | :--- | :--- | :--- |
| **`EMBC`** | Embecta Corp. | Gate 1 (Survival) | Revenue TTM = NR (missing period-locked SEC revenue) |
| **`GCO`** | GENESCO INC | Gate 1 (Survival) | Revenue TTM = NR (missing period-locked SEC revenue) |
| **`THC`** | TENET HEALTHCARE CORP | Gate 2 (Quality) | Piotroski F-Score = NR |
| **`INVA`** | Innoviva, Inc. | Gate 2 (Quality) | Piotroski F-Score = NR |
| **`MPC`** | Marathon Petroleum Corp | Gate 1 (Survival) | Revenue TTM = NR (missing period-locked SEC revenue) |
| **`ENS`** | EnerSys | Gate 1 (Survival) | Revenue TTM = NR (missing period-locked SEC revenue) |
| **`UVV`** | UNIVERSAL CORP /VA/ | 3B (Revenue) | Revenue TTM = NR |
| **`CRMD`** | CorMedix Inc. | 3B (Revenue) | Revenue TTM = NR |
| **`BLSM`** | BlossomHill Therapeutics, Inc. | 3B (Revenue) | Revenue TTM = NR |
| **`RLMD`** | RELMADA THERAPEUTICS, INC. | 3B (Revenue) | Revenue TTM = NR |
| **`IMMR`** | IMMERSION CORP | 3B (Revenue) | Revenue TTM = NR |
| **`SCTX`** | Scribe Therapeutics, Inc. | 3B (Revenue) | Revenue TTM = NR |
| **`AOUT`** | American Outdoor Brands, Inc. | 3B (Revenue) | Revenue TTM = NR |
| **`APT`** | ALPHA PRO TECH LTD | 3B (Revenue) | Revenue TTM = NR |
| **`ALDX`** | Aldeyra Therapeutics, Inc. | 3B (Revenue) | Revenue TTM = NR |
| **`TENX`** | TENAX THERAPEUTICS, INC. | 3B (Revenue) | Revenue TTM = NR |
| **`NSYS`** | NORTECH SYSTEMS INC | 3B (Revenue) | Revenue TTM = NR |
| **`CRWS`** | CROWN CRAFTS INC | 3B (Revenue) | Revenue TTM = NR |

### 🔬 Miracle Circuit Breaker Flags (`VER-4` — `2` Manual `10-K`/`8-K` Audits Required)

| Ticker | Company | Lane | Miracle Flag(s) |
| :--- | :--- | :---: | :--- |
| **`FIX`** | COMFORT SYSTEMS USA INC | Lane B | TTM/5Y FCF 4.48x > 2.5x — verify cyclical peak or one-off inflow |
| **`VRT`** | Vertiv Holdings Co | Lane B | TTM/5Y FCF 4.07x > 2.5x — verify cyclical peak or one-off inflow |

### 🗂️ Primary `$0/mo` Source Provenance & Freshness Registry

| Upstream Source | Endpoint / Origin | Last Refreshed | Status |
| :--- | :--- | :---: | :---: |
| **SEC EDGAR XBRL Data Lake** | `https://www.sec.gov/Archives/edgar/daily-index/xbrl/companyfacts.zip` | `2026-12-26 15:37 UTC` | Verified (5,311 rows) |
| **Nasdaq Public Equity Screener** | `https://api.nasdaq.com/api/screener/stocks` | `2026-12-31T14:57:24` | Verified (7,017 quotes; 4,029 1D flow) |
| **FRED Macro & Nominal GDP** | `https://fred.stlouisfed.org/graph/fredgraph.csv` | `2026-12-31` | Verified |
| **U.S. Treasury Daily Curve & FINRA Margin** | `https://home.treasury.gov · https://www.finra.org` | `2026-12-30` | Verified |
| **Schwab Market Data & OPRA Chains** | `https://api.schwabapi.com/marketdata/v1` | `2026-12-31 14:57 UTC` | Live (21 listed / 22 queried + SPY) |
| **FINRA / Nasdaq Bi-Monthly Short Interest & Earnings** | `https://api.nasdaq.com/api/quote/{symbol}/short-interest` | `2026-12-31 14:57 UTC` | Verified (21 SI · 22 earnings) |

</details>
