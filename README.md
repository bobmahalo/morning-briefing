# ☕ Antigravity Morning Briefing: Macro, Volatility & Screened Issuers
**Generated:** `2026-12-23 04:45 HST · 09:45 EST · 14:45 UTC` | **Quote Regime:** `LIVE RTH` | **Data Budget:** `$0/mo` Primary Feeds Only

[☕ Daily Morning Briefing](https://bobmahalo.github.io/morning-briefing/) | [🗂️ Single Stock Directory](https://bobmahalo.github.io/Single-Stock-Scan/) | [🗄️ Open SEC Data Lake](https://bobmahalo.github.io/morning-briefing/DATA_LAKE.html)

> **🏛️ True Stock Ownership & Custody Education:** Holding shares in broker "Street Name" means you only hold a beneficial entitlement while Cede & Co. holds legal title. Learn how Direct Registration (DRS) protects your shares from broker insolvency and short-lending at **[WhyDRS.org](https://www.whydrs.org)** ([Advocacy](https://www.whydrs.org/advocacy) | [Free Resources](https://www.whydrs.org/free-resources)).

> **Disclaimer:** *This report is for educational and informational purposes only and does not constitute financial advice. The author is not a licensed financial advisor. All investments carry risk, and you should conduct your own due diligence before making any financial decisions.*

---

## ☕ Daily Market Read — *Relief Bounce Inside Unresolved Stress*

On the surface, equity volatility has cooled from recent stress, yet primary trend structure remains unreclaimed. SPY closed the last completed session at $728.70 (trading near $730.46 live RTH)—1.1% below its $736.43 200D SMA (-6.5% off 52W highs) following a Fast 200D Break (-5.86% on 2026-11-20), while sitting 8.1% above its $674.01 100W floor. VIX has de-escalated to 17.35 (-51.7% off its 35.89 60D peak) with VIX/VIX3M back in calm contango (0.86x), even as broader risk proxies remain in deeper drawdown (QQQ -11.9% at 30.3% 20D RV; IWM -12.9% at 19.6% RV). Aggregate U.S. equity valuation remains historically elevated at 240.1% of nominal GDP ($79.40T total CIK-deduped U.S. equity cap).

Under the hood, options markets are not compensating short-volatility risk: SPY implied volatility at 12.4% sits 8.4 vol points below 20D realized volatility (20.8% RV; -8.4% VRP), and across the 25 screened issuers below, 8 liquid names also carry negative VRP while 8 clear positive-VRP liquidity criteria. The active Dec/Jan Unpin Window (Monthly OpEx 2027-01-15) and shortened holiday liquidity can temporarily compress front-end implied volatility via self-limiting dealer hedging flows ahead of January positioning resets. High-yield credit spreads sit at 357 bps and tightening—elevated concavity (43 bps below the 400 bps structural tripwire), while the CCC distressed tail sits at 1,342 bps (18.20% effective yield), and Moody's BAA10Y (156.0 bps) sits below its 159.3 bps 200D average. Across macro plumbing, the 10Y Treasury yields 5.02% (+2.86% TIPS real hurdle), Fed policy is tightening at 4.00%–4.25%, Fed net liquidity is expanding at $5.89T (+$66B over 30D), and FINRA margin leverage (3.19x Free Cash, -6.0% MoM) is in an active deleveraging unwind.

On the mechanical dashboard, the 20/50/30 SPY ladder currently marks T1 Scout (20%) CLEAR while keeping T2 Core (50%) LOCKED pending a full-volume weekly close above the $736.43 200D SMA and T3 (30%) LOCKED in reserve for a 200D backtest or deeper washout (with SPY dealer GEX placing the zero-gamma flip at $706.42 between the $720.00 Put Wall and $750.00 Call Wall). In the companion safety strip, GLD ($329.68 vs. $362.66 100W SMA) triggers the HYP-16 2-leg secular trap with both bullion and Gold/SPY below their 100W averages, while short-term sovereign reserves yield 4.45% on 3M T-Bills (5.00% state-tax-equivalent at 11%). Across the 25 screened issuers in Section 2, 8 meet all objective zone, earnings-clearance, positive-VRP, and option-liquidity criteria (LRN, SIG, PYPL, INTU, BKNG, CTSH (+2 more)); 16 carry volatility, thin-options, or 10-K audit flags, and 1 sits locked behind an imminent or unconfirmed earnings window.

*Deterministic prose synthesis of Sections 0–2 (`strategies/daily_market_read.py`); objective regime diagnostics for educational reference only.*

---

## Section 0: Market Mood, Total US Equity Capital Flow & Options Climate

> **🇺🇸 TOTAL US MARKET CAP: $79.40T** · `-$339.79B (-0.43%) 1d` · `4,038 of 5,309 companies`  
> *Flow Basis: Prior Close / Delayed Screener Snapshot (Nasdaq Public Screener) · CIK-Deduplicated (1 primary ticker / SEC CIK)*

| Total US Equity MCap (`$0` CIK-Deduped) | Buffett Indicator (`MCap / Nominal GDP`) | FINRA Margin Debt `% MCap` | Fed Net Liquidity `% MCap` |
| :---: | :---: | :---: | :---: |
| **$79.40T** (251 split-guarded) | **240.1%** (`$33.07T` Q3 2026) | **1.71%** (`$1.36T` Nov 2026) | **7.42%** (`$5.89T`) |

> **⚡ Options Climate Strip (`LIVE RTH`):** `VIX / VIX3M` *(Prior Close)*: **17.35 / 20.13** (`0.862x (Calm Slope — Contango)`) · `SPY VRP` (`Schwab 30D ATM IV · Live OPRA`): **IV 12.4% vs. 20D RV 20.8% → `-8.4%`** · Vomma Caution: **Clear (`VIX >= 15`)** · **NEGATIVE VRP (IV ≤ 20D RV) · Realized Vol Exceeds Implied Vol**

### 🌐 Global Benchmark Strip (Daily Cross-Asset Pulse)
> 📸 **PRIOR CLOSE:** Completed-Session Close `2026-12-22` · Fetched 2026-12-23 14:45 UTC

| **S&P 500**<br>`^GSPC` | **NASDAQ Comp**<br>`^IXIC` | **Russell 2000**<br>`^RUT` | **US 10Y Yield**<br>`^TNX` | **WTI Crude**<br>`CL=F` | **Gold**<br>`GC=F` | **Bitcoin**<br>`BTC-USD` | **VIX**<br>`^VIX` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **7,318.1** | **24,746.0** | **2,676.9** | **5.01%** | **$84.34** | **$3,607.30** | **$47,984** | **17.35** |
| `-0.42% 🔴` | `-1.08% 🔴` | `-0.70% 🔴` | `+0 bps ⚪` | `+2.93% 🔴` | `-0.79% 🔴` | `+6.67% 🟢` | `+0.35 🔴` |

### 🧭 Macro Regime & Economic Vitals
> 📅 **Macro Vitals Baseline:** As of `2026-12-23` (Current)

```text
┌───────────────────────────────────────────────────────────────────────────────────┐
│ MACRO REGIME & SYSTEM LIQUIDITY RADAR                                             │
├───────────────────────────────────────────────────────────────────────────────────┤
│ • Macro Weather Phase: REFLATION (Growth Accelerating | Inflation Rising)         │
│ • Fed Net Liquidity:   $5.89T (+$66B 30-Day Trend [Expanding])                    │
│ • Yield Curve (10Y-2Y): +17 bps (Bear Flattening - Front-End Policy Pressure)     │
│ • Credit Risk (HY OAS): 357 bps (-28 bps [Tightening]) - Elevated Concavity       │
│ • Margin Debt (FINRA): $1.36T (3.19x Free Cash | -6.0% MoM [Deleveraging Unwind]) │
│ • Allocation Posture:  60% Core | 15% Turnarounds | 5% Net-Nets | 20% Cash/T-Bill │
└───────────────────────────────────────────────────────────────────────────────────┘
```

| Economic Vital | Current Level | Prior Period | Directional Trend | Economic Context |
| :--- | :---: | :---: | :---: | :--- |
| **Real GDP Growth** | **+4.3%** | +2.2% | 📈 Accelerating | Annualized real GDP growth (FRED A191RL1Q225SBEA); QoQ pace shift *(Q3 2026)* |
| **Core CPI Inflation** | **2.9%** | 2.6% | 📈 Accelerating | Ex-Food & Energy YoY (FRED CPILFESL) *(Nov 2026)* |
| **Core PCE Inflation** | **3.4%** | 3.3% | 📈 Accelerating | Federal Reserve primary Core PCE inflation YoY (FRED PCEPILFE) *(Nov 2026)* |
| **Fed Funds Rate** | **4.00%–4.25%** | 3.75%–4.00% | 📈 Tightening | Federal Reserve policy target range & EFFR (FRED DFEDTARL/U, DFF) *(2026-12-23)* |
| **10Y - 2Y Spread** | **+17 bps** | 29 bps | 📉 Bear Flattening | 10Y (5.02%) minus 2Y (4.85%) vs. 30d prior (4.92% / 4.63%) *(2026-12-22)* |
| **10Y Real Yield (TIPS)** | **+2.86%** | +2.77% | 📈 Restrictive Hurdle | 10Y TIPS Real Yield (Nominal 10Y minus Breakeven Inflation); institutional real discount-rate hurdle (>2.0% compresses high-multiple growth). *(2026-12-22)* |
| **30Y Mortgage Spread** | **+213 bps (7.15%)** | +219 bps | 📉 Spread Compressing | 30Y Fixed Mortgage (7.15%) minus 10Y Treasury (+213 bps vs. ~170 bps norm); gauges MBS negative convexity and rate-volatility tax. *(2026-12-17)* |
| **Fed Net Liquidity** | **$5.89T** | $5.83T | 📈 +$66B 30D Trend | Net Liquidity Proxy (WALCL - TGA - ON RRP) tracking commercial bank reserve plumbing *(2026-12-16)* |
| **Credit Risk (HY OAS)** | **357 bps** | 385 bps | 📉 Tightening | ICE BofA US High Yield Index Option-Adjusted Spread (FRED BAMLH0A0HYM2); leading indicator for corporate default risk and market liquidity. *(Dec 21, 2026)* |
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
<summary>🏛️ <b>U.S. Treasury Yield Curve &amp; ICE BofA Corporate Credit Ladder (10Y `5.02%` | BBB Yield `6.21%` | HY OAS `357 bps` — Click to Expand)</b></summary>

> **Treasury Yield Curve (US Treasury, as of `2026-12-22`):** `10Y–3M`: `+57 bps` | `10Y–2Y`: `+17 bps` | `30Y–5Y`: `+55 bps`

| Tenor | Nominal Yield | 30D Prior | 30D $\Delta$ | TIPS Real Yield | Implied Breakeven |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **1M** | **`4.34%`** | `4.19%` | `+15 bps` | `—` | `—` |
| **3M** | **`4.45%`** | `4.32%` | `+13 bps` | `—` | `—` |
| **6M** | **`4.65%`** | `4.38%` | `+27 bps` | `—` | `—` |
| **1Y** | **`4.74%`** | `4.51%` | `+23 bps` | `—` | `—` |
| **2Y** | **`4.85%`** | `4.63%` | `+22 bps` | `—` | `—` |
| **3Y** | **`4.85%`** | `4.65%` | `+20 bps` | `—` | `—` |
| **5Y** | **`4.86%`** | `4.71%` | `+15 bps` | `+2.70%` | `2.16%` |
| **7Y** | **`4.92%`** | `4.80%` | `+12 bps` | `+2.77%` | `2.15%` |
| **10Y** | **`5.02%`** | `4.92%` | `+10 bps` | `+2.86%` | `2.16%` |
| **20Y** | **`5.44%`** | `5.34%` | `+10 bps` | `+3.11%` | `2.33%` |
| **30Y** | **`5.41%`** | `5.31%` | `+10 bps` | `+3.25%` | `2.16%` |

> **ICE BofA Corporate Credit Curves (FRED, as of `2026-12-21`):** Broad market benchmark curves across credit tiers (distinct from issuer-specific secondary TRACE trades). `BBB–AAA Quality Spread`: `+74 bps` | `CCC–BB HY Dispersion`: `+1,132 bps`

| Credit Tier (ICE BofA) | OAS (bps) | 7D OAS $\Delta$ | Effective Yield (%) |
| :--- | :---: | :---: | :---: |
| **AAA Investment Grade** | **`47 bps`** | `-4 bps` | **`5.64%`** |
| **AA Investment Grade** | **`68 bps`** | `-4 bps` | **`5.73%`** |
| **Single-A Investment Grade** | **`80 bps`** | `-4 bps` | **`5.80%`** |
| **BBB Investment Grade (IG Floor)** | **`121 bps`** | `-5 bps` | **`6.21%`** |
| **Broad IG Corporate Master** | **`96 bps`** | `-5 bps` | **`5.97%`** |
| **BB High Yield (Cross-Over)** | **`210 bps`** | `-26 bps` | **`6.96%`** |
| **Single-B High Yield** | **`399 bps`** | `-29 bps` | **`8.82%`** |
| **CCC & Lower (Distressed Tail)** | **`1,342 bps`** | `-32 bps` | **`18.20%`** |
| **Broad High Yield Master** | **`357 bps`** | `-28 bps` | **`8.41%`** |

</details>

<details markdown="1">
<summary>🪙 <b>Metals, Miners &amp; Dollar Cross-Asset Radar (GDX/GLD `0.2307` | DXY `106.16` | Gold/WTI `42.8x` | GSR `88.0x` — Click to Expand)</b></summary>

> **Daily Cross-Asset Metals Pulse (As of `2026-12-22`):** Policy Fork: 🟡 Tightening / Strong-USD Caution (`2015` Policy Archetype) | 5D Control: ⚪ Normal Inverse (Gold & DXY opposing)

| Cross-Asset Metric | Live Reading | Regime &amp; Institutional Context |
| :--- | :---: | :--- |
| **`GDX / GLD` (Miners vs. Bullion)** | **`0.2307`** | ⚪ Above `200D` avg (`0.2199`) (`GDX $76.05` / `GLD $329.68`); 5D ratio change `+2.30%` (passive context; `HYP-04`/`HYP-06` miner gates retired). |
| **`GDX / SPY` (`20D` Equity-Beta Filter)** | **`+3.55%`** | ⚪ Outperforming `SPY` (20D) — passive equity-beta diagnostic (miners carry equity-drawdown and dilution drag; not a Gold buy/sell gate). |
| **`DXY` vs. `200W` SMA &amp; Control** | **`106.16`** | ⚪ Strong-USD Regime (Above `200W`) vs. `200W SMA 102.15` (`+3.93%`); 5D `DXY` `+0.23%` vs. `GLD` `-1.21%` → ⚪ Normal Inverse (Gold & DXY opposing). |
| **`Gold × DXY` (FX-Adjusted Demand)** | **`351.70`** | Non-USD gold demand (`GLD × DXY / 100`, units `FX/oz`): 5D `-0.99%`, 20D `+4.93%`. |
| **Rolling `252D` OLS Betas (`GDX`)** | vs GLD `+1.53x` (`r=+0.88`); vs DXY `-4.83x` (`r=-0.49`) | Trailing `252D` OLS daily-return betas; 5D realized miner-to-gold torque: `+0.20x`. |
| **`Gold / WTI` (`GC=F / CL=F` Energy Margin)** | **`42.8x`** | Miner fuel-margin proxy (`GC=F $3,607.30` / `CL=F $84.34`); 20D ratio `-6.09%`. |
| **`Gold / Silver Ratio` (`GC=F / SI=F`)** | **`88.0x`** | ⚪ Elevated + Rising Real Yields (`DFII10 > 200D` — passive barometer; 20Y `HYP-45` audit showed cheap Silver lagged Gold `-5.80%/yr`) (`GC=F $3,607.30` / `SI=F $40.98`); `DFII10 +2.86%` vs. `200D +2.38%`; 20D ratio `+4.02%`. |

| Formula / Guardrail | Why This Metric (Not Raw `GLD / DXY` or `GDX / DXY`) |
| :--- | :--- |
| **Dimensional FX Hygiene (`Gold × DXY`)** | Gold is quoted in `USD/oz` while `DXY` is `FX/USD`. Dividing `GLD / DXY` produces squared-dollar units (`USD² / (oz·FX)`) that double-count dollar moves and mute simultaneous `Gold ↑ + DXY ↑` strength. Multiplying `GLD × DXY / 100` cancels `USD` to isolate non-USD global demand. |
| **Strong-USD Co-Rally Reality (`HYP-35` Retired)** | Over 20 years (`2007–2026`), Gold compounded `+10.26%/yr` during Strong-USD weeks (`DXY > 200W`) vs. `+6.41%/yr` during Weak-USD weeks (`28.5%` 13W co-rally rate), and locking Gold out when `DXY >= 200W` caused `5.88%/yr` drag. Treat `DXY` strictly as FX context, never a bearish Gold gate; miner ratios (`HYP-04`/`HYP-06`) are likewise passive context only. |
| **Energy Margin (`GC=F / CL=F`) Caveat** | Falling crude lowers mine diesel/power `AISC` costs alongside gold rebounds—expanding producer FCF from both ends—unless plunging oil signals recessionary contraction where miners trade as equities first and gold second. |
| **Spot GSR (`GC=F / SI=F`) Discipline (`HYP-45` Retired)** | Computed strictly from spot futures (`GC=F / SI=F`, never fee-decayed `GLD / SLV`). Our 20-year causal `HYP-45` audit (`1,032` weeks) falsified cheap-Silver rotation: even when `DFII10 <= 200D`, cheap Silver trailed Gold by `-3.59%/yr` (`+11.7%` vs. `+15.3%`), whereas rich Silver (`< 55`) under rising real yields averaged `-24.9%/yr`. Treat GSR strictly as a non-directional risk barometer, never a Silver-over-Gold buy trigger. |

</details>

🚨 **MACRO CATALYST COUNTDOWN:** 📅 in 16 Days: **Non-Farm Payrolls (NFP) & Unemployment** (2027-01-08) | 📅 in 21 Days: **Core CPI Inflation Data** (2027-01-13)

<details markdown="1">
<summary>📅 <b>Macro Event Radar: 45-Day IV Catalyst Breakdown (Click to Expand Table)</b></summary>

> **The Mechanics of Macro IV (Why Options Desks Care):**
> Heading into high-impact catalysts (FOMC, CPI, OPEX, QRA), market participants aggressively buy option protection, driving Implied Volatility (IV) to expand. The moment uncertainty is resolved, volatility collapses into an immediate **IV Crush**.
> For deep-value allocators, major macro catalysts create temporary liquidity air pockets—driving panic mispricings that fill our deterministic limit order tranches.

| Date | Catalyst Event | Countdown | Impact Tier | Options IV Reaction (Transmission Mechanism) |
| :--- | :--- | :---: | :---: | :--- |
| **2027-01-08** | Non-Farm Payrolls (NFP) & Unemployment | 📅 in 16 Days | ⚡ High | Labor market health gauge; sets recession vs soft-landing trajectory and front-end rate curve. |
| **2027-01-13** | Core CPI Inflation Data | 📅 in 21 Days | 🔥 Critical | Primary Fed inflation anchor; upside surprise drives yield spike & equity multiple compression. |
| **2027-01-14** | PPI Wholesale Inflation | 📅 in 22 Days | ⚡ High | Upstream wholesale pricing; leading indicator for corporate gross margin compression. |
| **2027-01-15** | Monthly OPEX | 📅 in 23 Days | 🔥 Critical | Dealer gamma expiry; unpinning of major strike magnets & synthetic delta hedge rebalancing. |
| **2027-01-27** | FOMC Rate Decision & Press Conference | 📅 in 35 Days | 🔥 Critical | Policy statement at 2:00 PM ET resets discount rate; post-decision press conference (2:30 PM ET) drives rapid IV crush. |
| **2027-02-03** | Treasury Quarterly Refunding Announcement (QRA) | 📅 in 42 Days | 🔥 Critical | Treasury auction supply shock; coupon supply drains dealer liquidity & term premium surges. |
| **2027-02-05** | Non-Farm Payrolls (NFP) & Unemployment | 📅 in 44 Days | ⚡ High | Labor market health gauge; sets recession vs soft-landing trajectory and front-end rate curve. |

</details>

<details markdown="1">
<summary>📘 <b>Section 0 Methodology & Provenance: CIK-Deduped Total US Market Cap, Liquidity Ratios & VRP Climate (Click to Expand)</b></summary>

> **Why CIK-Deduplication Matters (`$5T+` Double-Count Prevention):** Nasdaq's public equity screener reports combined company market capitalization across dual-class share classes (e.g., `GOOGL` and `GOOG`, `BRK-A` and `BRK-B`). Summing raw ticker rows double-counts mega-cap dual-class issuers. Anchoring strictly to **1 primary common ticker per SEC `CIK`** from `master_universe.sqlite` eliminates share-class double-counting while excluding ETFs and foreign `20-F` ADRs. Split-diverged issuers (`VER-1`: `> 15%` price-matched share-count divergence, `SEC Shares × Nasdaq Price` vs. `Nasdaq MCap`) use Nasdaq's split-adjusted market cap for the aggregate total while split-day return anomalies (`|pct_change| > 90%`) are excluded from the 1D dollar-flow sum. Because Nasdaq's public screener API reflects prior-close / delayed screener snapshots rather than live intraday RTH prints, 1D flow is labeled truthfully as a screener snapshot.

$$\Delta \$_{1\text{d}} = \sum_{i \in \text{CIK}} \left( M_{i,\text{curr}} - \frac{M_{i,\text{curr}}}{1 + r_{i,1\text{d}}} \right), \qquad \text{Buffett Indicator} = \frac{\sum M_{i,\text{curr}}}{\text{Nominal US GDP (FRED GDP)}}$$

| Metric | Exact Formula / Rule | Primary `$0/mo` Origin |
| :--- | :--- | :--- |
| **Total US Equity MCap** | Sum of `market_cap_nasdaq` across unique SEC `CIK`s (`4,038` / `5,309` covered; `0` dup CIKs dropped) | SEC EDGAR `company_tickers.json` + Nasdaq Public Screener |
| **1D Dollar Flow** | Exact prior-close inversion $M_{\text{curr}} / (1 + r_{1\text{d}})$; `0` split-day outliers (`abs(r) > 90%`) excluded | Nasdaq Screener `pctchange` / `netchange` (`Prior Close / Delayed Screener Snapshot (Nasdaq Public Screener)`) |
| **Buffett Indicator** | Total CIK-Deduped US MCap divided by Quarterly SAAR Nominal GDP | FRED Series `GDP` (Billions USD, SAAR) |
| **FINRA Margin `% MCap`** | FINRA Rule 4521(d) Customer Margin Debit Balances divided by Total US MCap | FINRA Margin Statistics (`~3-week` monthly publication lag) |
| **Fed Net Liquidity `% MCap`** | $(\text{WALCL} - \text{TGA} - \text{ON RRP}) / \text{Total US MCap}$ | Federal Reserve H.4.1 via FRED (`WALCL`, `WTREGEN`, `RRPONTSYD`) |
| **Volatility Slope (`VIX / VIX3M`)** | 30-day `VIX` divided by 3-month `VIX3M`: `< 0.98x` = **Calm Slope — Contango** (near-term crash insurance is cheaper than 3-month, normal market); `0.98–1.05x` = **Flat / Watchful**; `>= 1.05x` = **Near-Term Stress — Backwardation** (traders paying up for immediate crash protection). | CBOE `^VIX` & `^VIX3M` (Prior Close) |
| **Options Climate (`VRP`)** | $\text{VRP} = \text{IV}_{\sim 30\text{D ATM}} - \text{RV}_{20\text{D}}$ using standard Call+Put average ATM IV nearest `30 DTE` (`14–45 DTE`); flags `VIX < 15` low-vol Vomma tail-convexity risk | Schwab OPRA `SPY` Chain (`Live OPRA` during RTH / `Prior Settlement` off-hours; `VIX` fallback explicitly labeled if offline) |
| **Daily Market Read (Top Narrative)** | Pure Layer-3 deterministic prose synthesis (`strategies/daily_market_read.py`) combining Surface Tape vs. Trend, Options/Credit/Macro Plumbing, and Objective Gate Posture with zero hardcoded figures or LLM calls | Derived strictly from Sections 0–2 live inputs (educational regime diagnostics only) |

</details>

---

## Section 1: `SPY` Structural Levels & Regime Command Card (`$0`)

> **📡 Data Clocks:** **Equity/Macro Trend Gates:** `Prior Close 2026-12-22` · **OPRA Options/GEX:** `Live OPRA` (`LIVE RTH` — Regular Trading Hours (04:45 HST / 09:45 EST); live two-sided equity & OPRA quotes.)  
> *Computed directly from `models/tactical_dip_model.py` (completed-session bars) + `models/gex_engine.py` (Schwab OPRA chain).*

| `SPY` Spot & Regime | Structural Levels (`200D` / `100W`) | Regime Gates (`T1 / T2 / T3`) | `VIX` Peak De-Escalation | `SPY` Dealer GEX & OpEx | `SPY` `VRP` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **$728.70** *(Prior Close 2026-12-22)*<br>52W DD: `-6.5%` · `SCOUT_TOE_DIP_READY` | 200D: **$736.43** (`-1.1%`)<br>100W: **$674.01** (`+8.1%`) · Mid-Week (Wait Fri) | T1 (20%): 🟢 CLEAR<br>T2 (50%): 🟡 LOCKED · T3 (30%): 🟡 LOCKED | **🟢 CONFIRMED**<br>VIX/3M: `0.86x` · HY OAS: `357 bps` | Live Spot **$730.46** · ZGL: **$706.42** *(Live OPRA)*<br>Put $720.00 / Call $750.00 · OpEx `2027-01-15` | IV 12.4% (30D) vs RV 20.8% (`-8.4%`) |

### 🪙 Companion Macro Safety Strip: Gold (`100W` + `HYP-16`) & Cash T-Bill Ladder

| Gold (`GLD` / `100W SMA`) | `HYP-16` 2-Leg Secular Trap | Gold Gates (`Scout / Scale`) | `1M` T-Bill | `3M` (`13W`) T-Bill | `6M` T-Bill | State-Tax-Free HYSA Eq (`11%` State) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **$329.68** vs `$362.66` (🔴 Below 100W) | **🚨 ACTIVE (2013 Trap)** (`Gold/SPY` Below 100W) | 🔴 BELOW 100W / 🔴 BELOW 100W | `4.34%` | **`4.45%`** | `4.65%` | **`5.00%`** |

> **🧭 Regime & Plumbing Context:** ⚠️ **Dec/Jan Unpin Window** (Monthly OpEx `2027-01-15` · VIXOpEx `2027-01-20`) · ⚠️ **Fast 200D Break** (`-5.86%` on `2026-11-20`) · CCC OAS `1,342 bps` / Yield `18.20%` · BAA10Y `156.0 bps` (Below 200D `159.3 bps`) · QQQ `-11.9%` · RV `30.3%` / IWM `-12.9%` · RV `19.6%`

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

> **Dual-Lane Screen (`Rule 15` Downstream Consumer):** **Lane A (Fortress Compounders & Net-Cash Value):** `15` · **Lane B (Rate-Anchored Quality Leaders on Pullback, Floor `max(2.50%, 0.75 × 4.45% 13W T-Bill) = 3.34% (≤ 29.9x Owner FCF)`):** `10`  
> **Condition Flag Breakdown:** `🟢 8 In Zone · VRP > 0 · Liquid Opts` · `🟠 16 In Zone · Vol/Opts/Audit Flag` · `🟡 0 Above Zone` · `🚫 1 Earnings Window`

| Ticker | Condition Flag | Spot & Value Floor | Chart & Support Zone | Earnings & Window | Vol & Options Book | Smart Money (`$0`) | Structural Levels |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`LRN`** (`Lane A · 3A`)<br>*Stride, Inc. · -0.49%* | **🟢 IN ZONE · VRP > 0 · LIQUID OPTS** | **$81.64** *(ZG IV $133.62, +64%)*<br>OwnFCF `14.0%` · Pio `7/9` · Alt `5.2` | **-21.2%** off 52W · < 200D ($85.41)<br>Zone: $76.72–$85.41 *(100W $105.39)* | **Jan 26 (34d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`23 DTE`) | **IV 31.3% / RV 28.6% (`+2.7%` VRP)**<br>Liquid Opts (OI 2,227) · Live RTH | Form4 `+$49.91M` (`7P`) · `13D:1`<br>FINRA SI: `19.7%` (+20.0%) | ATR: T2 `$79.18` / T3 `$76.72`<br>Put/Call Wall `$80.00` / `$85.00` *(2nd tell)* |
| **`SIG`** (`Lane A · 3A`)<br>*SIGNET JEWELERS LTD · +0.17%* | **🟢 IN ZONE · VRP > 0 · LIQUID OPTS** | **$98.79** *(ZG IV $129.55, +31%)*<br>OwnFCF `13.6%` · Pio `8/9` · Alt `3.3` | **-23.6%** off 52W · > 200D ($94.58)<br>Zone: $85.82–$109.87 *(100W $85.82)* | **Mar 18 (85d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`23 DTE`) | **IV 47.9% / RV 45.2% (`+2.6%` VRP)**<br>Liquid Opts (OI 3,438) · Live RTH | Form4 `-$863K` · `13D:1`<br>FINRA SI: `10.2%` (-19.9%) | ATR: T2 `$94.33` / T3 `$89.87`<br>Put/Call Wall `$95.00` / `$110.00` *(2nd tell)* |
| **`PYPL`** (`Lane A · 3A`)<br>*PayPal Holdings, Inc. · +0.33%* | **🟢 IN ZONE · VRP > 0 · LIQUID OPTS** | **$55.80** *(ZG IV $68.36, +22%)*<br>OwnFCF `11.5%` · Pio `8/9` · Alt `1.9` | **-11.1%** off 52W · > 200D ($51.76)<br>Zone: $52.64–$68.36 *(100W $59.75)* | **Feb 02 (41d)** *(Confirmed)*<br>Clean Exp: Jan 22 (`30 DTE`) | **IV 29.8% / RV 28.2% (`+1.6%` VRP)**<br>Liquid Opts (OI 364) · Live RTH | Form4 `-$6.39M` (`1P`) · `13G:4`<br>FINRA SI: `3.5%` (-0.6%) | ATR: T2 `$54.22` / T3 `$52.64`<br>Put/Call Wall `$55.00` / `$60.00` *(2nd tell)* |
| **`INTU`** (`Lane A · 3A`)<br>*INTUIT INC. · +0.32%* | **🟢 IN ZONE · VRP > 0 · LIQUID OPTS** | **$278.90** *(ZG IV $290.57, +4%)*<br>OwnFCF `9.6%` · Pio `7/9` · Alt `4.5` | **-58.9%** off 52W · < 200D ($332.77)<br>Zone: $258.14–$290.57 *(100W $510.21)* | **Feb 25 (64d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`23 DTE`) | **IV 42.6% / RV 23.2% (`+19.5%` VRP)**<br>Liquid Opts (OI 4,624) · Live RTH | Form4 `-$130.10M` (`1P`) · `13G:2`<br>FINRA SI: `3.0%` (-4.8%) | ATR: T2 `$268.52` / T3 `$258.14`<br>Put/Call Wall `$250.00` / `$290.00` *(2nd tell)* |
| **`BKNG`** (`Lane B`)<br>*Booking Holdings Inc. · +0.18%* | **🟢 IN ZONE · VRP > 0 · LIQUID OPTS** | **$153.10** *(ZG IV $135.20, -12%)*<br>FCF* `8.1%` · Pio `NR` · Alt `6.1` | **-30.6%** off 52W · < 200D ($171.68)<br>Zone: $142.46–$171.68 *(100W $190.46)* | **Feb 24 (63d)** *(Confirmed)*<br>Clean Exp: Jan 22 (`30 DTE`) | **IV 35.4% / RV 30.7% (`+4.7%` VRP)**<br>Liquid Opts (OI 295) · Live RTH | Form4 `-$52.11M` · `13G:2`<br>FINRA SI: `2.1%` (+1.6%) | ATR: T2 `$147.78` / T3 `$142.46`<br>Put/Call Wall `$152.00` / `$154.00` *(2nd tell)* |
| **`CTSH`** (`Lane B`)<br>*COGNIZANT TECHNOLOGY SOLUT… · -0.35%* | **🟢 IN ZONE · VRP > 0 · LIQUID OPTS** | **$59.84** *(ZG IV $54.04, -10%)*<br>OwnFCF `8.1%` · Pio `7/9` · Alt `5.2` | **-31.2%** off 52W · > 200D ($57.01)<br>Zone: $55.36–$73.98 *(100W $68.00)* | **Feb 03 (42d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`23 DTE`) | **IV 37.8% / RV 32.9% (`+4.9%` VRP)**<br>Liquid Opts (OI 9,976) · Live RTH | Form4 `-$4.01M` (`1P`) · `13G:6`<br>FINRA SI: `6.1%` (+35.5%) | ATR: T2 `$57.60` / T3 `$55.36`<br>Put/Call Wall `$55.00` / `$60.00` *(2nd tell)* |
| **`LII`** (`Lane B`)<br>*LENNOX INTERNATIONAL INC · +0.22%* | **🟢 IN ZONE · VRP > 0 · LIQUID OPTS** | **$351.90** *(ZG IV $211.44, -40%)*<br>OwnFCF `6.8%` · Pio `5/9` · Alt `5.7` | **-40.1%** off 52W · < 200D ($439.11)<br>Zone: $328.42–$439.11 *(100W $503.47)* | **Feb 03 (42d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`23 DTE`) | **IV 35.8% / RV 33.0% (`+2.8%` VRP)**<br>Liquid Opts (OI 293) · Live RTH | Form4 `-$1.47M` · `13G:5`<br>FINRA SI: `6.0%` (-24.1%) | ATR: T2 `$340.16` / T3 `$328.42`<br>GEX omitted *(OI 1,090)* |
| **`WSM`** (`Lane B`)<br>*WILLIAMS SONOMA INC · +0.37%* | **🟢 IN ZONE · VRP > 0 · LIQUID OPTS** | **$176.06** *(ZG IV $110.78, -37%)*<br>OwnFCF `5.8%` · Pio `4/9` · Alt `6.7` | **-35.9%** off 52W · < 200D ($216.01)<br>Zone: $163.26–$216.01 *(100W $197.12)* | **Mar 17 (84d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`23 DTE`) | **IV 36.7% / RV 30.1% (`+6.6%` VRP)**<br>Liquid Opts (OI 1,914) · Live RTH | Form4 `NR` · `13G:7`<br>FINRA SI: `5.5%` (+9.4%) | ATR: T2 `$169.66` / T3 `$163.26`<br>GEX omitted *(OI 5,644)* |
| **`M`** (`Lane A · 3A`)<br>*Macy's, Inc. · +0.78%* | **🟠 IN ZONE · VRP < 0** | **$18.03** *(ZG IV $42.51, +136%)*<br>OwnFCF `28.8%` · Pio `7/9` · Alt `2.6` | **-32.2%** off 52W · < 200D ($21.90)<br>Zone: $16.59–$21.90 *(100W $18.58)* | **Mar 17 (84d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`23 DTE`) | **IV 39.0% / RV 75.0% (`-35.9%` VRP)**<br>Liquid Opts (OI 18,091) · Live RTH | Form4 `-$4.34M` · `13G:6`<br>FINRA SI: `11.9%` (-12.1%) | ATR: T2 `$17.31` / T3 `$16.59`<br>Put/Call Wall `$17.00` / `$23.00` *(2nd tell)* |
| **`STRT`** (`Lane A · 3B`)<br>*STRATTEC SECURITY CORP · +1.05%* | **🟠 IN ZONE · THIN/NO OPTS** | **$58.00** *(ZG IV $127.69, +120%)*<br>OwnFCF `15.2%` · Pio `9/9` · Alt `4.6` | **-37.6%** off 52W · < 200D ($72.53)<br>Zone: $54.10–$72.53 *(100W $66.60)* | **Feb 04 (43d)** *(Confirmed)*<br>No Listed Opts | **IV NR / RV 38.3% (`NR` VRP)**<br>No Listed Opts · Live RTH | Form4 `+$286K` (`3P`) · `13D:1`<br>FINRA SI: `7.4%` (+2.3%) | ATR: T2 `$56.05` / T3 `$54.10`<br>No Listed Opts |
| **`LEA`** (`Lane A · 3A`)<br>*LEAR CORP · +0.98%* | **🟠 IN ZONE · VRP < 0** | **$100.41** *(ZG IV $96.39, -4%)*<br>OwnFCF `13.2%` · Pio `6/9` · Alt `2.7` | **-33.2%** off 52W · < 200D ($124.26)<br>Zone: $94.45–$124.26 *(100W $112.03)* | **Feb 04 (43d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`23 DTE`) | **IV 27.7% / RV 35.8% (`-8.1%` VRP)**<br>Thin Opts (OI 145) · Live RTH | Form4 `-$15.53M` · `13G:3`<br>FINRA SI: `7.8%` (+11.8%) | ATR: T2 `$97.43` / T3 `$94.45`<br>GEX omitted *(OI 183)* |
| **`UEIC`** (`Lane A · 3B`)<br>*UNIVERSAL ELECTRONICS INC · 0.00%* | **🟠 IN ZONE · THIN/NO OPTS** | **$4.26** *(ZG IV $6.96, +63%)*<br>OwnFCF `12.2%` · Pio `8/9` · Alt `2.9` | **-39.8%** off 52W · < 200D ($4.69)<br>Zone: $3.70–$4.69 *(100W $5.05)* | **Mar 11 (78d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`23 DTE`) | **IV 83.5% / RV 52.5% (`+31.0%` VRP)**<br>Thin Opts (OI 0) · Live RTH | Form4 `-$5.48M` · `13D:3`<br>FINRA SI: `1.4%` (-0.1%) | ATR: T2 `$3.98` / T3 `$3.70`<br>GEX omitted *(OI 4)* |
| **`ADBE`** (`Lane A · 3A`)<br>*ADOBE INC. · +0.20%* | **🟠 IN ZONE · VRP < 0** | **$206.30** *(ZG IV $246.99, +20%)*<br>OwnFCF `10.6%` · Pio `7/9` · Alt `6.7` | **-42.6%** off 52W · < 200D ($241.11)<br>Zone: $189.56–$241.11 *(100W $308.77)* | **Mar 11 (78d)** *(Confirmed)*<br>Clean Exp: Jan 22 (`30 DTE`) | **IV 33.3% / RV 37.1% (`-3.8%` VRP)**<br>Liquid Opts (OI 561) · Live RTH | Form4 `-$48.78M` (`1P`) · `13G:5`<br>FINRA SI: `4.6%` (-1.6%) | ATR: T2 `$197.93` / T3 `$189.56`<br>Put/Call Wall `$190.00` / `$210.00` *(2nd tell)* |
| **`DFIN`** (`Lane A · 3A`)<br>*Donnelley Financial Soluti… · +0.64%* | **🟠 IN ZONE · THIN/NO OPTS** | **$58.70** *(ZG IV $63.40, +8%)*<br>OwnFCF `10.1%` · Pio `6/9` · Alt `5.1` | **-18.5%** off 52W · > 200D ($50.07)<br>Zone: $51.17–$61.23 *(100W $51.17)* | **Feb 17 (56d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`23 DTE`) | **IV 39.8% / RV 30.7% (`+9.1%` VRP)**<br>Thin Opts (OI 10) · Live RTH | Form4 `-$12.96M` (`3P`) · `13G:5`<br>FINRA SI: `3.0%` (-4.5%) | ATR: T2 `$56.61` / T3 `$54.52`<br>GEX omitted *(OI 30)* |
| **`DECK`** (`Lane A · 3A`)<br>*DECKERS OUTDOOR CORP · +0.35%* | **🟠 IN ZONE · VRP < 0** | **$75.50** *(ZG IV $91.09, +21%)*<br>OwnFCF `10.0%` · Pio `6/9` · Alt `7.5` | **-38.3%** off 52W · < 200D ($93.97)<br>Zone: $70.24–$91.09 *(100W $103.46)* | **Jan 28 (36d)** *(Confirmed)*<br>Clean Exp: Jan 22 (`30 DTE`) | **IV 35.9% / RV 41.0% (`-5.1%` VRP)**<br>Liquid Opts (OI 507) · Live RTH | Form4 `-$1.05M` · `13G:5`<br>FINRA SI: `8.1%` (-1.4%) | ATR: T2 `$72.87` / T3 `$70.24`<br>Put/Call Wall `$75.00` / `$85.00` *(2nd tell)* |
| **`CRUS`** (`Lane A · 3A`)<br>*CIRRUS LOGIC, INC. · -0.37%* | **🟠 IN ZONE · VRP < 0** | **$108.26** *(ZG IV $114.20, +6%)*<br>OwnFCF `8.3%` · Pio `8/9` · Alt `10.4` | **-40.0%** off 52W · < 200D ($134.72)<br>Zone: $101.16–$114.20 *(100W $122.08)* | **Feb 02 (41d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`23 DTE`) | **IV 33.9% / RV 43.7% (`-9.8%` VRP)**<br>Thin Opts (OI 109) · Live RTH | Form4 `-$12.70M` · `13G:3`<br>FINRA SI: `7.0%` (-2.9%) | ATR: T2 `$104.71` / T3 `$101.16`<br>GEX omitted *(OI 633)* |
| **`EGAN`** (`Lane A · 3B`)<br>*EGAIN Corp · +0.63%* | **🟠 IN ZONE · THIN/NO OPTS** | **$4.79** *(ZG IV $6.79, +42%)*<br>OwnFCF `7.4%` · Pio `8/9` · Alt `-0.3` | **-58.4%** off 52W · < 200D ($6.69)<br>Zone: $4.17–$6.69 *(100W $7.37)* | **Feb 02 (41d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`23 DTE`) | **IV 101.3% / RV 66.0% (`+35.3%` VRP)**<br>Thin Opts (OI 0) · Live RTH | Form4 `-$240K` · `13G:1`<br>FINRA SI: `5.0%` (+15.1%) | ATR: T2 `$4.48` / T3 `$4.17`<br>GEX omitted *(OI 20)* |
| **`CODA`** (`Lane A · 3B`)<br>*Coda Octopus Group, Inc. · +1.03%* | **🟠 IN ZONE · THIN/NO OPTS** | **$9.06** *(ZG IV $8.35, -8%)*<br>OwnFCF `5.4%` · Pio `7/9` · Alt `10.9` | **-47.6%** off 52W · < 200D ($10.49)<br>Zone: $8.38–$10.49 *(100W $9.33)* | **Jan 28 (36d)** *(Confirmed)*<br>No Listed Opts | **IV NR / RV 44.5% (`NR` VRP)**<br>No Listed Opts · Live RTH | Form4 `-$1.32M` · `13G:2`<br>FINRA SI: `2.3%` (+24.0%) | ATR: T2 `$8.72` / T3 `$8.38`<br>No Listed Opts |
| **`WSO`** (`Lane B`)<br>*WATSCO INC · -0.08%* | **🟠 IN ZONE · THIN/NO OPTS** | **$276.17** *(ZG IV $186.63, -32%)*<br>OwnFCF `5.9%` · Pio `5/9` · Alt `6.5` | **-39.8%** off 52W · < 200D ($348.33)<br>Zone: $254.09–$348.33 *(100W $391.60)* | **Feb 16 (55d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`23 DTE`) | **IV 36.0% / RV 33.5% (`+2.5%` VRP)**<br>Thin Opts (OI 86) · Live RTH | Form4 `-$2.97M` · `13G:7`<br>FINRA SI: `NR` | ATR: T2 `$265.13` / T3 `$254.09`<br>GEX omitted *(OI 419)* |
| **`FIX`** (`Lane B`)<br>*COMFORT SYSTEMS USA INC · +0.13%* | **🟠 IN ZONE · 🔬 VERIFY 10-K** | **$1,174.67** *(ZG IV $834.27, -29%)*<br>OwnFCF `5.8%` · Pio `7/9` · Alt `5.4` `🔬` | **-43.4%** off 52W · < 200D ($1,580.90)<br>Zone: $1,075.99–$1,580.90 *(100W $1,077.02)* | **Feb 18 (57d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`23 DTE`) | **IV 54.6% / RV 56.6% (`-2.0%` VRP)**<br>Liquid Opts (OI 1,420) · Live RTH | Form4 `-$43K` · `13G:7`<br>FINRA SI: `3.9%` (+57.8%) | ATR: T2 `$1,125.33` / T3 `$1,075.99`<br>GEX omitted *(OI 3,400)* |
| **`CMI`** (`Lane B`)<br>*CUMMINS INC · +0.35%* | **🟠 IN ZONE · VRP < 0** | **$445.81** *(ZG IV $251.99, -44%)*<br>OwnFCF `5.6%` · Pio `NR` · Alt `4.3` | **-39.6%** off 52W · < 200D ($577.87)<br>Zone: $421.23–$577.87 *(100W $479.47)* | **Feb 04 (43d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`23 DTE`) | **IV 32.9% / RV 35.2% (`-2.2%` VRP)**<br>Liquid Opts (OI 1,265) · Live RTH | Form4 `-$27.65M` (`1P`) · `13G:5`<br>FINRA SI: `2.9%` (-9.0%) | ATR: T2 `$433.52` / T3 `$421.23`<br>GEX omitted *(OI 2,666)* |
| **`ON`** (`Lane B`)<br>*ON SEMICONDUCTOR CORP · -0.25%* | **🟠 IN ZONE · VRP < 0** | **$67.89** *(ZG IV $42.20, -38%)*<br>OwnFCF `5.5%` · Pio `4/9` · Alt `4.6` | **-49.7%** off 52W · < 200D ($82.82)<br>Zone: $60.53–$82.82 *(100W $64.23)* | **Feb 08 (47d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`23 DTE`) | **IV 56.7% / RV 77.8% (`-21.1%` VRP)**<br>Liquid Opts (OI 26,728) · Live RTH | Form4 `-$19.28M` · `13G:5`<br>FINRA SI: `7.5%` (+1.1%) | ATR: T2 `$64.21` / T3 `$60.53`<br>Put/Call Wall `$65.00` / `$75.00` *(2nd tell)* |
| **`VRT`** (`Lane B`)<br>*Vertiv Holdings Co · -0.62%* | **🟠 IN ZONE · 🔬 VERIFY 10-K** | **$180.59** *(ZG IV $92.23, -49%)*<br>OwnFCF `4.4%` · Pio `5/9` · Alt `5.1` `🔬` | **-52.5%** off 52W · < 200D ($265.51)<br>Zone: $157.91–$265.51 *(100W $192.11)* | **Feb 10 (49d)** *(Confirmed)*<br>Clean Exp: Jan 22 (`30 DTE`) | **IV 56.4% / RV 81.2% (`-24.7%` VRP)**<br>Liquid Opts (OI 452) · Live RTH | Form4 `-$130.29M` · `13G:4`<br>FINRA SI: `3.7%` (+30.2%) | ATR: T2 `$169.25` / T3 `$157.91`<br>Put/Call Wall `$180.00` / `$200.00` *(2nd tell)* |
| **`NXT`** (`Lane B`)<br>*Nextpower Inc. · -0.17%* | **🟠 IN ZONE · VRP < 0** | **$75.44** *(ZG IV $41.07, -46%)*<br>OwnFCF `4.0%` · Pio `3/9` · Alt `4.7` | **-53.8%** off 52W · < 200D ($101.34)<br>Zone: $68.44–$101.34 *(100W $84.06)* | **Jan 27 (35d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`23 DTE`) | **IV 59.1% / RV 62.5% (`-3.5%` VRP)**<br>Liquid Opts (OI 9,449) · Live RTH | Form4 `-$48.54M` · `13G:8`<br>FINRA SI: `7.3%` (+2.8%) | ATR: T2 `$71.94` / T3 `$68.44`<br>Put/Call Wall `$70.00` / `$90.00` *(2nd tell)* |
| **`RAVE`** (`Lane A · 3B`)<br>*RAVE RESTAURANT GROUP, INC… · +0.66%* | **🚫 EARNINGS WINDOW** | **$2.31** *(ZG IV $4.02, +74%)*<br>OwnFCF `11.3%` · Pio `6/9` · Alt `11.6` | **-35.8%** off 52W · < 200D ($2.69)<br>Zone: $2.07–$2.69 *(100W $2.80)* | **Unconfirmed** *(Fail-Closed)*<br>Clean Exp: Jan 15 (`23 DTE`) | **IV 194.6% / RV 51.0% (`+143.6%` VRP)**<br>Thin Opts (OI 0) · Live RTH | Form4 `NR` · `13D:1`<br>FINRA SI: `0.5%` (+0.3%) | ATR: T2 `$2.19` / T3 `$2.07`<br>GEX omitted *(OI 451)* |

<details markdown="1">
<summary>🔍 <b>Comprehensive Per-Ticker Audit Table (25 Screened Issuers: SSR Archive, ROIC, SBC, Debt/FCF, ATR Levels, Ex-Div, Smart Money & Secondary GEX — Click to Expand)</b></summary>

> **Single-Stock Archive:** Existing per-ticker executive cards remain archived at [🗂️ Single Stock Directory](https://bobmahalo.github.io/Single-Stock-Scan/) (linked inline via `[SSR]` below where an archive card exists).  
> **Secondary Single-Stock GEX Disclaimer:** Put/Call Walls are displayed strictly for liquid high-OI chains (`wall OI >= 500`, `structural OI >= 2,000`) as a secondary microstructure tell. In single stocks, customer call buying and institutional put selling can invert Naive OI dealer gamma polarity.

| Ticker & Lane | ROIC (`5Y` / `TTM`) | SBC `% OCF` | Debt / FCF | OwnFCF vs. 13W T-Bill | `T1 / T2 / T3` ATR Levels | `30d ADDV` (`2%` Ref) | Ex-Div & Yield | Form 4 / 13D / FINRA SI Detail | 13F & Secondary GEX |
| :--- | :---: | :---: | :---: | :---: | :--- | :---: | :---: | :--- | :--- |
| **`LRN`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/LRN.html) | `16.5%` *(5Y)* | `4.5%` | Net Cash | `+9.59%` | T1 $81.64 · T2 $79.18 · T3 $76.72 | $64.07M (`$1.28M`) | `NR` | Form4 `+$49.91M` (`7P`) · SCHEDULE 13D (2026-11-10) · SI `19.7%` · DTC `9.2d` *(2-pt NYSE)* | Put `$80.00` / Call `$85.00` (OI `6,476`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`SIG`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/SIG.html) | `29.0%` *(5Y)* | `4.0%` | `1.7Y` | `+9.12%` | T1 $98.79 · T2 $94.33 · T3 $89.87 | $110.68M (`$2.21M`) | Jan 22 (`1.41%`) | Form4 `-$863K` · SCHEDULE 13G/A (2026-11-16) · SI `10.2%` · DTC `5.0d` *(2-pt NYSE)* | Put `$95.00` / Call `$110.00` (OI `14,704`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`PYPL`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/PYPL.html) | `20.9%` *(5Y)* | `13.8%` | `0.6Y` | `+7.03%` | T1 $55.80 · T2 $54.22 · T3 $52.64 | $540.27M (`$10.81M`) | Mar 04 (`1.01%`) | Form4 `-$6.39M` (`1P`) · SCHEDULE 13G/A (2026-07-29) · SI `3.5%` · DTC `2.9d` · Streak `0` | Put `$55.00` / Call `$60.00` (OI `169,500`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`INTU`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/INTU.html) | `14.5%` *(5Y)* | `21.7%` | `0.4Y` | `+5.11%` | T1 $278.90 · T2 $268.52 · T3 $258.14 | $1.11B (`$22.25M`) | Jan 08 (`2.00%`) | Form4 `-$130.10M` (`1P`) · SCHEDULE 13G (2026-04-30) · SI `3.0%` · DTC `2.0d` · Streak `0` | Put `$250.00` / Call `$290.00` (OI `24,031`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`BKNG`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/BKNG.html) | `87.5%` *(5Y)* | `NR` *(unadj. FCF*)* | `0.5Y` | `+3.66%` | T1 $153.10 · T2 $147.78 · T3 $142.46 | $1.00B (`$20.03M`) | Mar 11 (`1.11%`) | Form4 `-$52.11M` · SCHEDULE 13G (2026-04-29) · SI `2.1%` · DTC `2.5d` · Streak `1` | Put `$152.00` / Call `$154.00` (OI `34,913`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`CTSH`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/CTSH.html) | `18.8%` *(5Y)* | `7.2%` | `0.3Y` | `+3.66%` | T1 $59.84 · T2 $57.60 · T3 $55.36 | $328.04M (`$6.56M`) | Feb 16 (`2.19%`) | Form4 `-$4.01M` (`1P`) · SCHEDULE 13G/A (2026-11-10) · SI `6.1%` · DTC `4.8d` · Streak `1` | Put `$55.00` / Call `$60.00` (OI `23,631`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`LII`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/LII.html) | `95.9%` *(5Y)* | `2.4%` | `2.4Y` | `+2.30%` | T1 $351.90 · T2 $340.16 · T3 $328.42 | $269.41M (`$5.39M`) | Dec 31 (`1.56%`) | Form4 `-$1.47M` · SCHEDULE 13G/A (2026-11-16) · SI `6.0%` · DTC `2.8d` *(2-pt NYSE)* | GEX omitted (OI `1,090`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`WSM`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/WSM.html) | `42.1%` *(5Y)* | `8.1%` | `0.4Y` | `+1.30%` | T1 $176.06 · T2 $169.66 · T3 $163.26 | $329.61M (`$6.59M`) | Jan 15 (`1.67%`) | Form4 `NR` · SCHEDULE 13G (2026-08-07) · SI `5.5%` · DTC `4.9d` *(2-pt NYSE)* | GEX omitted (OI `5,644`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`M`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/M.html) | `10.6%` *(5Y)* | `3.6%` | `3.1Y` | `+24.34%` | T1 $18.03 · T2 $17.31 · T3 $16.59 | $179.67M (`$3.59M`) | Mar 15 (`4.27%`) | Form4 `-$4.34M` · SCHEDULE 13G/A (2026-07-31) · SI `11.9%` · DTC `5.0d` *(2-pt NYSE)* | Put `$17.00` / Call `$23.00` (OI `116,775`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`STRT`** (Lane A · 3B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/STRT.html) | `7.5%` *(5Y)* | `7.1%` | Net Cash | `+10.74%` | T1 $58.00 · T2 $56.05 · T3 $54.10 | $3.16M (`$63K`) | `NR` | Form4 `+$286K` (`3P`) · SCHEDULE 13G/A (2026-12-04) · SI `7.4%` · DTC `5.5d` · Streak `1` | GEX omitted (OI `0`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`LEA`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/LEA.html) | `11.2%` *(5Y)* | `NR` *(5Y med)* | `3.7Y` | `+8.70%` | T1 $100.41 · T2 $97.43 · T3 $94.45 | $64.11M (`$1.28M`) | Mar 09 (`3.14%`) | Form4 `-$15.53M` · SCHEDULE 13G (2026-04-30) · SI `7.8%` · DTC `6.5d` *(2-pt NYSE)* | GEX omitted (OI `183`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`UEIC`** (Lane A · 3B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/UEIC.html) | `-3.4%` *(5Y)* | `18.6%` | Net Cash | `+7.74%` | T1 $4.26 · T2 $3.98 · T3 $3.70 | $613K (`$12K`) | `NR` | Form4 `-$5.48M` · SCHEDULE 13D/A (2026-11-18) · SI `1.4%` · DTC `1.3d` · Streak `0` | GEX omitted (OI `4`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`ADBE`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/ADBE.html) | `58.2%` *(5Y)* | `19.2%` | `0.1Y` | `+6.16%` | T1 $206.30 · T2 $197.93 · T3 $189.56 | $1.12B (`$22.50M`) | `NR` | Form4 `-$48.78M` (`1P`) · SCHEDULE 13G (2026-08-07) · SI `4.6%` · DTC `4.4d` · Streak `0` | Put `$190.00` / Call `$210.00` (OI `55,905`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`DFIN`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/DFIN.html) | `19.9%` *(5Y)* | `15.1%` | `0.6Y` | `+5.67%` | T1 $58.70 · T2 $56.61 · T3 $54.52 | $19.25M (`$385K`) | `NR` | Form4 `-$12.96M` (`3P`) · SCHEDULE 13G (2026-10-30) · SI `3.0%` · DTC `2.4d` *(2-pt NYSE)* | GEX omitted (OI `30`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`DECK`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/DECK.html) | `84.0%` *(5Y)* | `4.1%` | Net Cash | `+5.54%` | T1 $75.50 · T2 $72.87 · T3 $70.24 | $341.15M (`$6.82M`) | `NR` | Form4 `-$1.05M` · SCHEDULE 13G (2026-11-13) · SI `8.1%` · DTC `2.7d` *(2-pt NYSE)* | Put `$75.00` / Call `$85.00` (OI `18,307`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`CRUS`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/CRUS.html) | `19.7%` *(5Y)* | `14.2%` | Net Cash | `+3.83%` | T1 $108.26 · T2 $104.71 · T3 $101.16 | $80.60M (`$1.61M`) | `NR` | Form4 `-$12.70M` · SCHEDULE 13G (2026-04-29) · SI `7.0%` · DTC `4.8d` · Streak `0` | GEX omitted (OI `633`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`EGAN`** (Lane A · 3B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/EGAN.html) | `34.3%` *(5Y)* | `24.8%` | Net Cash | `+2.97%` | T1 $4.79 · T2 $4.48 · T3 $4.17 | $1.07M (`$21K`) | `NR` | Form4 `-$240K` · SCHEDULE 13G/A (2026-03-26) · SI `5.0%` · DTC `6.6d` · Streak `1` | GEX omitted (OI `20`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`CODA`** (Lane A · 3B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/CODA.html) | `10.3%` *(5Y)* | `1.5%` | Net Cash | `+0.94%` | T1 $9.06 · T2 $8.72 · T3 $8.38 | $629K (`$13K`) | `NR` | Form4 `-$1.32M` · SCHEDULE 13G/A (2026-08-28) · SI `2.3%` · DTC `2.3d` · Streak `1` | GEX omitted (OI `0`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`WSO`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/WSO.html) | `26.9%` *(5Y)* | `4.9%` | `0.0Y` | `+1.48%` | T1 $276.17 · T2 $265.13 · T3 $254.09 | $202.57M (`$4.05M`) | Jan 19 (`4.72%`) | Form4 `-$2.97M` · SCHEDULE 13G/A (2026-05-14) · SI `NR` | GEX omitted (OI `419`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`FIX`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/FIX.html) | `19.2%` *(5Y)* | `1.2%` | Net Cash | `+1.40%` | T1 $1,174.67 · T2 $1,125.33 · T3 $1,075.99 | $587.67M (`$11.75M`) | Feb 12 (`0.33%`) | Form4 `-$43K` · SCHEDULE 13G/A (2026-05-06) · SI `3.9%` · DTC `1.8d` *(2-pt NYSE)* | GEX omitted (OI `3,400`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`CMI`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/CMI.html) | `19.2%` *(5Y)* | `NR` *(5Y med)* | `1.3Y` | `+1.15%` | T1 $445.81 · T2 $433.52 · T3 $421.23 | $677.92M (`$13.56M`) | Feb 22 (`2.00%`) | Form4 `-$27.65M` (`1P`) · SCHEDULE 13G (2026-11-10) · SI `2.9%` · DTC `2.1d` *(2-pt NYSE)* | GEX omitted (OI `2,666`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`ON`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/ON.html) | `17.8%` *(5Y)* | `8.4%` | `0.2Y` | `+1.10%` | T1 $67.89 · T2 $64.21 · T3 $60.53 | $633.48M (`$12.67M`) | `NR` | Form4 `-$19.28M` · SCHEDULE 13G/A (2026-10-07) · SI `7.5%` · DTC `2.9d` · Streak `2` | Put `$65.00` / Call `$75.00` (OI `53,271`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`VRT`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/VRT.html) | `17.3%` *(5Y)* | `1.6%` | Net Cash | `-0.01%` | T1 $180.59 · T2 $169.25 · T3 $157.91 | $1.15B (`$22.92M`) | Feb 24 (`0.20%`) | Form4 `-$130.29M` · SCHEDULE 13G/A (2026-10-27) · SI `3.7%` · DTC `1.9d` *(2-pt NYSE)* | Put `$180.00` / Call `$200.00` (OI `80,899`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`NXT`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/NXT.html) | `59.2%` *(5Y)* | `NR` *(5Y med)* | Net Cash | `-0.44%` | T1 $75.44 · T2 $71.94 · T3 $68.44 | $198.70M (`$3.97M`) | `NR` | Form4 `-$48.54M` · SCHEDULE 13G/A (2026-11-05) · SI `7.3%` · DTC `3.2d` · Streak `5` | Put `$70.00` / Call `$90.00` (OI `20,324`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`RAVE`** (Lane A · 3B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/RAVE.html) | `50.0%` *(5Y)* | `7.2%` | Net Cash | `+6.88%` | T1 $2.31 · T2 $2.19 · T3 $2.07 | $115K (`$2K`) | `NR` | Form4 `NR` · SCHEDULE 13D/A (2026-05-15) · SI `0.5%` · DTC `2.3d` · Streak `4` | GEX omitted (OI `451`) · V2.1 DERA bulk 13F NEW/EXITS queued |

</details>

<details markdown="1">
<summary>📘 <b>Section 2 Methodology & Provenance: Lane A/B Math, Rate-Anchored Floor, Objective Condition Flags & Structural Levels (Click to Expand)</b></summary>

$$\text{Owner FCF} = \text{FCF}_{\text{TTM}} - \text{SBC}_{\text{TTM}}, \qquad \text{Lane B Floor} = \max\!\left(2.50\%,\; 0.75 \times r_{13\text{W T-Bill}}\right)$$

| Pillar | Objective Definition & Formula | Data Origin & Caveats |
| :--- | :--- | :--- |
| **Lane A (Fortress Value)** | Direct downstream consumer of `strategies/sequenced_stock_engines.py` (`Engine 3A` Core Durable Compounders + `Engine 3B` Cash-Flow-Confirmed Net-Cash Value; all qualifying survivors included without clipping). Requires period-locked `A = A` SEC XBRL flows (`0` stale-FY backfills), multi-year ROIC/FCF persistence, and Zero-Growth Owner IV coverage. | SEC EDGAR CompanyFacts / DERA Statement Ledger (`master_universe.sqlite`) |
| **Lane B (Rate-Anchored Leaders)** | Operating companies (`Is_Financial_Or_REIT = 0`), `MCap >= $10B`, price-invariant split-verified (`VER-1`: `SEC Shares × Nasdaq Price` vs. `Nasdaq MCap` within `15%`, so mid-week price drops never falsely quarantine clean companies), live-priced `Owner FCF Yield = Owner FCF_TTM / (SEC Shares × Live Spot) >= 3.34%` (`max(2.50%, 0.75 × 4.45% 13W T-Bill) = 3.34% (≤ 29.9x Owner FCF)`), `ROIC >= 15%` (`5Y` median primary; `TTM` fallback tagged), `SBC <= 25% OCF` (unreported SBC explicitly flagged `FCF*`), `Altman Z >= 1.81` or Net Cash, `Debt/FCF <= 3.5Y` or Net Cash, pulled back `>= 15%` off 52W high OR `< 200D SMA`. Missing secondary composites (`Piotroski = NR`) remain visible as `NR` rather than silently hiding qualifying leaders. | Adapts dynamically to live share prices and the canonical `3M` U.S. Treasury Bill rate with zero hardcoded P/E multiples. |
| **4-State Condition Flags** | Purely objective state classification (zero trade recommendations): `🟢 IN ZONE · VRP > 0 · LIQUID OPTS` indicates spot inside structural zone + confirmed earnings outside a clean `14–45 DTE` window + `VRP > 0` (horizon-matched `~30D` / clean-expiry standard Call+Put average ATM IV minus `20D RV`) + settled OTM Put OI (`>= 250` on clean expiry or `>= 500` in window) + zero `🔬` outlier flags; `🟠 IN ZONE · VRP < 0` / `VRP ≤ 0` / `THIN/NO OPTS` / `🔬 VERIFY 10-K` marks which secondary condition is unmet; `🟡 ABOVE ZONE ($X)` marks spot above the zone ceiling; `🚫 EARNINGS WINDOW` fails closed on imminent (`<= 14d`), in-window, or unconfirmed earnings. Support Zone ceiling anchors to the tightest overhead support/value level (`min` of qualifying ceilings `>= spot`). | Multi-source `$0` Earnings Cascade: Nasdaq Summary → `yfinance` → unconfirmed SEC `8-K` Item `2.02` cadence. |
| **Options Book & Structural Levels** | Morning Briefing V2 reports chain-level facts only (zero strike selection or order directives). Excludes non-standard corporate-action deliverables (`multiplier != 100` / adjusted roots), computes `VRP` from standard Call+Put average ATM IV on the clean pre-earnings `14–45 DTE` expiry (nearest `30 DTE`, never `2–4 DTE` front-week noise), distinguishes **`No Listed Opts`** (live Schwab response with `0` listed contracts) from **`Chain Offline`** (feed unavailable), and pairs `14D` ATR reference levels (`T2 = Spot − 1×ATR`, `T3 = Spot − 2×ATR`) with liquid high-OI Put/Call Walls (`wall OI >= 500`, `structural OI >= 2,000`) as a secondary tell. | Schwab OPRA API (`models/option_contract_utils.py`). |
| **Smart Money (`$0`) & Lags** | `Form 4` (2-business-day filing window), `SEC 13D/13G` (5-business-day activist threshold, scanned across both local stock vaults and bulk `submissions.zip`), and bi-monthly settled `FINRA Short Interest` (`~10-day` settlement publication lag; Nasdaq full history + `$0` Yahoo FINRA fallback for NYSE issuers, distinct from noisy daily Reg SHO short volume). Quarterly SEC DERA bulk `13F NEW/EXITS` (45-day lag) is queued for `V2.1`. | SEC EDGAR Submissions + OpenInsider + Nasdaq/FINRA Short Interest Feeds. |

</details>

---

## Section 3: Data Integrity, Miracles & Quarantine Log

> **🛡️ Integrity Stamp:** `6` Feeds Verified · **`175` Auto-Quarantined** · **`2` Miracle Checks** · Generated `2026-12-23 04:45 HST · 09:45 EST · 14:45 UTC`

<details markdown="1">
<summary>🔬 <b>Open Full Data Integrity, Auto-Quarantine (175), Miracle Audit (2) & Source Provenance Log (Click to Expand)</b></summary>

### 🚫 `VER-1` Split & Market-Cap Auto-Quarantines (`25` largest of `153` shown)

| Ticker | Company | Gate / Rule | Exact Exclusion Reason |
| :--- | :--- | :--- | :--- |
| **`WMB`** | WILLIAMS COMPANIES, INC. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 2.08x (51.8% > 15% tolerance; SEC $89.99B vs. Nasdaq $186.85B; probable post-filing forward split / share lag) |
| **`SNDK`** | Sandisk Corp | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 9.00x (88.9% > 15% tolerance; SEC $13.14B vs. Nasdaq $118.23B; probable post-filing forward split / share lag) |
| **`CVNA`** | CARVANA CO. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.49x (32.9% > 15% tolerance; SEC $59.95B vs. Nasdaq $89.39B; probable post-filing forward split / share lag) |
| **`KMB`** | KIMBERLY CLARK CORP | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.85x (45.8% > 15% tolerance; SEC $33.66B vs. Nasdaq $62.10B; probable post-filing forward split / share lag) |
| **`ONC`** | BeOne Medicines Ltd. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 13.00x (1200.0% > 15% tolerance; SEC $667.14B vs. Nasdaq $51.32B; probable reverse split / share overhang) |
| **`SYY`** | SYSCO CORP | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.19x (15.7% > 15% tolerance; SEC $38.02B vs. Nasdaq $45.09B; probable post-filing forward split / share lag) |
| **`SKYD`** | Skydance Corp | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 4.48x (77.7% > 15% tolerance; SEC $9.72B vs. Nasdaq $43.58B; probable post-filing forward split / share lag) |
| **`TKO`** | TKO Group Holdings, Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 2.54x (60.7% > 15% tolerance; SEC $16.62B vs. Nasdaq $42.27B; probable post-filing forward split / share lag) |
| **`FOXA`** | Fox Corp | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.32x (24.4% > 15% tolerance; SEC $31.29B vs. Nasdaq $41.40B; probable post-filing forward split / share lag) |
| **`SYM`** | Symbotic Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 5.05x (80.2% > 15% tolerance; SEC $4.48B vs. Nasdaq $22.63B; probable post-filing forward split / share lag) |
| **`QNT`** | Quantinuum Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 7.22x (86.2% > 15% tolerance; SEC $2.32B vs. Nasdaq $16.74B; probable post-filing forward split / share lag) |
| **`SITM`** | SITIME Corp | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 3.00x (66.7% > 15% tolerance; SEC $4.92B vs. Nasdaq $14.77B; probable post-filing forward split / share lag) |
| **`VNOM`** | Viper Energy, Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.86x (46.2% > 15% tolerance; SEC $7.67B vs. Nasdaq $14.26B; probable post-filing forward split / share lag) |
| **`RIG`** | Transocean Ltd. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.95x (48.6% > 15% tolerance; SEC $5.44B vs. Nasdaq $10.59B; probable post-filing forward split / share lag) |
| **`KNTK`** | Kinetik Holdings Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 2.00x (50.1% > 15% tolerance; SEC $4.76B vs. Nasdaq $9.55B; probable post-filing forward split / share lag) |
| **`SUPN`** | Supernus, Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.76x (43.2% > 15% tolerance; SEC $3.94B vs. Nasdaq $6.94B; probable post-filing forward split / share lag) |
| **`CWEN`** | Clearway Energy, Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 5.86x (82.9% > 15% tolerance; SEC $1.13B vs. Nasdaq $6.61B; probable post-filing forward split / share lag) |
| **`MWH`** | SOLV Energy, Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.53x (34.8% > 15% tolerance; SEC $3.71B vs. Nasdaq $5.69B; probable post-filing forward split / share lag) |
| **`BROS`** | Dutch Bros Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.26x (20.9% > 15% tolerance; SEC $4.46B vs. Nasdaq $5.64B; probable post-filing forward split / share lag) |
| **`ANDG`** | Andersen Group Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 7.03x (85.8% > 15% tolerance; SEC $0.79B vs. Nasdaq $5.54B; probable post-filing forward split / share lag) |
| **`RRR`** | Red Rock Resorts, Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.82x (45.0% > 15% tolerance; SEC $2.77B vs. Nasdaq $5.03B; probable post-filing forward split / share lag) |
| **`EE`** | Excelerate Energy, Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 3.50x (71.4% > 15% tolerance; SEC $1.35B vs. Nasdaq $4.74B; probable post-filing forward split / share lag) |
| **`LGN`** | Legence Corp. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.39x (28.3% > 15% tolerance; SEC $3.12B vs. Nasdaq $4.35B; probable post-filing forward split / share lag) |
| **`MBLY`** | Mobileye Global Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 3.37x (70.3% > 15% tolerance; SEC $1.20B vs. Nasdaq $4.06B; probable post-filing forward split / share lag) |
| **`WBI`** | WaterBridge Infrastructure LLC | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 2.23x (55.1% > 15% tolerance; SEC $1.82B vs. Nasdaq $4.05B; probable post-filing forward split / share lag) |

*(128 additional smaller-cap `VER-1` split/share-lag rows auto-quarantined across the operating universe.)*

### 🧾 `VER-2` Missing Core GAAP (`= NR`) & `VER-3` Fail-Closed Earnings Locks (`22` of `22` shown)

| Ticker | Company | Gate / Rule | Exact Exclusion Reason |
| :--- | :--- | :--- | :--- |
| **`KMX`** | CARMAX INC | Gate 1 (Solvency) | Altman Z = NR without liquid cash shield |
| **`EMBC`** | Embecta Corp. | Gate 1 (Survival) | Revenue TTM = NR (missing period-locked SEC revenue) |
| **`GCO`** | GENESCO INC | Gate 1 (Survival) | Revenue TTM = NR (missing period-locked SEC revenue) |
| **`THC`** | TENET HEALTHCARE CORP | Gate 2 (Quality) | Piotroski F-Score = NR |
| **`OSK`** | OSHKOSH CORP | Gate 2 (Quality) | Piotroski F-Score = NR |
| **`FLOC`** | Flowco Holdings Inc. | Gate 2 (Quality) | Piotroski F-Score = NR |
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
| **`ALDX`** | Aldeyra Therapeutics, Inc. | 3B (Revenue) | Revenue TTM = NR |
| **`APT`** | ALPHA PRO TECH LTD | 3B (Revenue) | Revenue TTM = NR |
| **`TENX`** | TENAX THERAPEUTICS, INC. | 3B (Revenue) | Revenue TTM = NR |
| **`NSYS`** | NORTECH SYSTEMS INC | 3B (Revenue) | Revenue TTM = NR |
| **`CRWS`** | CROWN CRAFTS INC | 3B (Revenue) | Revenue TTM = NR |
| **`RAVE`** | RAVE RESTAURANT GROUP, INC. | VER-3 / Fail-Closed Earnings | Earnings date unconfirmed (sec_8k_202_cadence) — short-put eligibility locked |

### 🔬 Miracle Circuit Breaker Flags (`VER-4` — `2` Manual `10-K`/`8-K` Audits Required)

| Ticker | Company | Lane | Miracle Flag(s) |
| :--- | :--- | :---: | :--- |
| **`FIX`** | COMFORT SYSTEMS USA INC | Lane B | TTM/5Y FCF 4.48x > 2.5x — verify cyclical peak or one-off inflow |
| **`VRT`** | Vertiv Holdings Co | Lane B | TTM/5Y FCF 4.07x > 2.5x — verify cyclical peak or one-off inflow |

### 🗂️ Primary `$0/mo` Source Provenance & Freshness Registry

| Upstream Source | Endpoint / Origin | Last Refreshed | Status |
| :--- | :--- | :---: | :---: |
| **SEC EDGAR XBRL Data Lake** | `https://www.sec.gov/Archives/edgar/daily-index/xbrl/companyfacts.zip` | `2026-12-20 01:24 UTC` | Verified (5,309 rows) |
| **Nasdaq Public Equity Screener** | `https://api.nasdaq.com/api/screener/stocks` | `2026-12-23T14:45:31` | Verified (7,010 quotes; 4,038 1D flow) |
| **FRED Macro & Nominal GDP** | `https://fred.stlouisfed.org/graph/fredgraph.csv` | `2026-12-23` | Verified |
| **U.S. Treasury Daily Curve & FINRA Margin** | `https://home.treasury.gov · https://www.finra.org` | `2026-12-22` | Verified |
| **Schwab Market Data & OPRA Chains** | `https://api.schwabapi.com/marketdata/v1` | `2026-12-23 14:45 UTC` | Live (23 listed / 25 queried + SPY) |
| **FINRA / Nasdaq Bi-Monthly Short Interest & Earnings** | `https://api.nasdaq.com/api/quote/{symbol}/short-interest` | `2026-12-23 14:45 UTC` | Verified (24 SI · 25 earnings) |

</details>
