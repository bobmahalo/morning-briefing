# ☕ Antigravity Morning Briefing: Macro, Volatility & Screened Issuers
**Generated:** `2026-12-24 04:46 HST · 09:46 EST · 14:46 UTC` | **Quote Regime:** `LIVE RTH` | **Data Budget:** `$0/mo` Primary Feeds Only

[☕ Daily Morning Briefing](https://bobmahalo.github.io/morning-briefing/) | [🗂️ Single Stock Directory](https://bobmahalo.github.io/Single-Stock-Scan/) | [🗄️ Open SEC Data Lake](https://bobmahalo.github.io/morning-briefing/DATA_LAKE.html)

> **🏛️ True Stock Ownership & Custody Education:** Holding shares in broker "Street Name" means you only hold a beneficial entitlement while Cede & Co. holds legal title. Learn how Direct Registration (DRS) protects your shares from broker insolvency and short-lending at **[WhyDRS.org](https://www.whydrs.org)** ([Advocacy](https://www.whydrs.org/advocacy) | [Free Resources](https://www.whydrs.org/free-resources)).

> **Disclaimer:** *This report is for educational and informational purposes only and does not constitute financial advice. The author is not a licensed financial advisor. All investments carry risk, and you should conduct your own due diligence before making any financial decisions.*

---

## ☕ Daily Market Read — *Defensive Stress — Structural Vetoes Active*

On the surface, equity volatility has cooled from recent stress, yet primary trend structure remains unreclaimed. SPY closed the last completed session at $734.44 (trading near $738.07 live RTH)—0.3% below its $736.72 200D SMA (-5.7% off 52W highs), while sitting 9.0% above its $674.01 100W floor. VIX has de-escalated to 15.68 (-56.3% off its 35.89 60D peak) with VIX/VIX3M back in calm contango (0.82x), even as broader risk proxies remain in deeper drawdown (QQQ -10.8% at 29.4% 20D RV; IWM -12.6% at 19.6% RV). Aggregate U.S. equity valuation remains historically elevated at 242.1% of nominal GDP ($80.05T total CIK-deduped U.S. equity cap).

Under the hood, options markets are not compensating short-volatility risk: SPY implied volatility at 10.8% sits 10.1 vol points below 20D realized volatility (20.9% RV; -10.1% VRP), and across the 25 screened issuers below, 9 liquid names also carry negative VRP while 7 clear positive-VRP liquidity criteria. The active Dec/Jan Unpin Window (Monthly OpEx 2027-01-15) and shortened holiday liquidity can temporarily compress front-end implied volatility via self-limiting dealer hedging flows ahead of January positioning resets. High-yield credit spreads sit at 358 bps and tightening—elevated concavity (42 bps below the 400 bps structural tripwire), while the CCC distressed tail sits at 1,341 bps (18.17% effective yield), and Moody's BAA10Y (158.0 bps) sits just below its 159.2 bps 200D average. Across macro plumbing, the 10Y Treasury yields 5.03% (+2.86% TIPS real hurdle), Fed policy is tightening at 4.00%–4.25%, Fed net liquidity is expanding at $5.89T (+$66B over 30D), and FINRA margin leverage (3.19x Free Cash, -6.0% MoM) is in an active deleveraging unwind.

On the mechanical dashboard, active structural vetoes (Scheduled holiday half-day session — holiday VIX decay artifact & thin order book.) currently hold SPY deployment gates closed (with SPY dealer GEX placing the zero-gamma flip at $708.58 between the $720.00 Put Wall and $750.00 Call Wall). In the companion safety strip, GLD ($331.31 vs. $362.66 100W SMA) triggers the HYP-16 2-leg secular trap with both bullion and Gold/SPY below their 100W averages, while short-term sovereign reserves yield 4.46% on 3M T-Bills (5.01% state-tax-equivalent at 11%). Across the 25 screened issuers in Section 2, 7 meet all objective zone, earnings-clearance, positive-VRP, and option-liquidity criteria (LRN, INTU, BKNG, CTSH, LII, WSM (+1 more)); 17 carry volatility, thin-options, or 10-K audit flags, and 1 sits locked behind an imminent or unconfirmed earnings window.

*Deterministic prose synthesis of Sections 0–2 (`strategies/daily_market_read.py`); objective regime diagnostics for educational reference only.*

---

## Section 0: Market Mood, Total US Equity Capital Flow & Options Climate

> **🇺🇸 TOTAL US MARKET CAP: $80.05T** · `+$655.49B (+0.83%) 1d` · `4,037 of 5,309 companies`  
> *Flow Basis: Prior Close / Delayed Screener Snapshot (Nasdaq Public Screener) · CIK-Deduplicated (1 primary ticker / SEC CIK)*

| Total US Equity MCap (`$0` CIK-Deduped) | Buffett Indicator (`MCap / Nominal GDP`) | FINRA Margin Debt `% MCap` | Fed Net Liquidity `% MCap` |
| :---: | :---: | :---: | :---: |
| **$80.05T** (252 split-guarded) | **242.1%** (`$33.07T` Q3 2026) | **1.70%** (`$1.36T` Nov 2026) | **7.36%** (`$5.89T`) |

> **⚡ Options Climate Strip (`LIVE RTH`):** `VIX / VIX3M` *(Prior Close)*: **15.68 / 19.16** (`0.818x (Calm Slope — Contango)`) · `SPY VRP` (`Schwab 29D ATM IV · Live OPRA`): **IV 10.8% vs. 20D RV 20.9% → `-10.1%`** · Vomma Caution: **Clear (`VIX >= 15`)** · **NEGATIVE VRP (IV ≤ 20D RV) · Realized Vol Exceeds Implied Vol**

### 🌐 Global Benchmark Strip (Daily Cross-Asset Pulse)
> 📸 **PRIOR CLOSE:** Completed-Session Close `2026-12-23` · Fetched 2026-12-24 14:47 UTC

| **S&P 500**<br>`^GSPC` | **NASDAQ Comp**<br>`^IXIC` | **Russell 2000**<br>`^RUT` | **US 10Y Yield**<br>`^TNX` | **WTI Crude**<br>`CL=F` | **Gold**<br>`GC=F` | **Bitcoin**<br>`BTC-USD` | **VIX**<br>`^VIX` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **7,378.4** | **25,029.0** | **2,688.8** | **5.03%** | **$81.29** | **$3,618.60** | **$46,999** | **15.68** |
| `+0.82% 🟢` | `+1.14% 🟢` | `+0.45% 🟢` | `+2 bps 🔴` | `-3.62% 🟢` | `+0.31% 🟢` | `-2.05% 🔴` | `-1.67 🟢` |

### 🧭 Macro Regime & Economic Vitals
> 📅 **Macro Vitals Baseline:** As of `2026-12-24` (Current)

```text
┌───────────────────────────────────────────────────────────────────────────────────┐
│ MACRO REGIME & SYSTEM LIQUIDITY RADAR                                             │
├───────────────────────────────────────────────────────────────────────────────────┤
│ • Macro Weather Phase: REFLATION (Growth Accelerating | Inflation Rising)         │
│ • Fed Net Liquidity:   $5.89T (+$66B 30-Day Trend [Expanding])                    │
│ • Yield Curve (10Y-2Y): +17 bps (Bear Flattening - Front-End Policy Pressure)     │
│ • Credit Risk (HY OAS): 358 bps (-33 bps [Tightening]) - Elevated Concavity       │
│ • Margin Debt (FINRA): $1.36T (3.19x Free Cash | -6.0% MoM [Deleveraging Unwind]) │
│ • Allocation Posture:  60% Core | 15% Turnarounds | 5% Net-Nets | 20% Cash/T-Bill │
└───────────────────────────────────────────────────────────────────────────────────┘
```

| Economic Vital | Current Level | Prior Period | Directional Trend | Economic Context |
| :--- | :---: | :---: | :---: | :--- |
| **Real GDP Growth** | **+4.3%** | +2.2% | 📈 Accelerating | Annualized real GDP growth (FRED A191RL1Q225SBEA); QoQ pace shift *(Q3 2026)* |
| **Core CPI Inflation** | **2.9%** | 2.6% | 📈 Accelerating | Ex-Food & Energy YoY (FRED CPILFESL) *(Nov 2026)* |
| **Core PCE Inflation** | **3.4%** | 3.3% | 📈 Accelerating | Federal Reserve primary Core PCE inflation YoY (FRED PCEPILFE) *(Nov 2026)* |
| **Fed Funds Rate** | **4.00%–4.25%** | 3.75%–4.00% | 📈 Tightening | Federal Reserve policy target range & EFFR (FRED DFEDTARL/U, DFF) *(2026-12-24)* |
| **10Y - 2Y Spread** | **+17 bps** | 29 bps | 📉 Bear Flattening | 10Y (5.03%) minus 2Y (4.86%) vs. 30d prior (4.92% / 4.63%) *(2026-12-23)* |
| **10Y Real Yield (TIPS)** | **+2.86%** | +2.79% | 📈 Restrictive Hurdle | 10Y TIPS Real Yield (Nominal 10Y minus Breakeven Inflation); institutional real discount-rate hurdle (>2.0% compresses high-multiple growth). *(2026-12-23)* |
| **30Y Mortgage Spread** | **+212 bps (7.15%)** | +219 bps | 📉 Spread Compressing | 30Y Fixed Mortgage (7.15%) minus 10Y Treasury (+212 bps vs. ~170 bps norm); gauges MBS negative convexity and rate-volatility tax. *(2026-12-17)* |
| **Fed Net Liquidity** | **$5.89T** | $5.83T | 📈 +$66B 30D Trend | Net Liquidity Proxy (WALCL - TGA - ON RRP) tracking commercial bank reserve plumbing *(2026-12-16)* |
| **Credit Risk (HY OAS)** | **358 bps** | 391 bps | 📉 Tightening | ICE BofA US High Yield Index Option-Adjusted Spread (FRED BAMLH0A0HYM2); leading indicator for corporate default risk and market liquidity. *(Dec 22, 2026)* |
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
<summary>🏛️ <b>U.S. Treasury Yield Curve &amp; ICE BofA Corporate Credit Ladder (10Y `5.03%` | BBB Yield `6.21%` | HY OAS `358 bps` — Click to Expand)</b></summary>

> **Treasury Yield Curve (US Treasury, as of `2026-12-23`):** `10Y–3M`: `+57 bps` | `10Y–2Y`: `+17 bps` | `30Y–5Y`: `+55 bps`

| Tenor | Nominal Yield | 30D Prior | 30D $\Delta$ | TIPS Real Yield | Implied Breakeven |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **1M** | **`4.35%`** | `4.20%` | `+15 bps` | `—` | `—` |
| **3M** | **`4.46%`** | `4.37%` | `+9 bps` | `—` | `—` |
| **6M** | **`4.66%`** | `4.45%` | `+21 bps` | `—` | `—` |
| **1Y** | **`4.75%`** | `4.57%` | `+18 bps` | `—` | `—` |
| **2Y** | **`4.86%`** | `4.63%` | `+23 bps` | `—` | `—` |
| **3Y** | **`4.86%`** | `4.69%` | `+17 bps` | `—` | `—` |
| **5Y** | **`4.87%`** | `4.74%` | `+13 bps` | `+2.69%` | `2.18%` |
| **7Y** | **`4.93%`** | `4.81%` | `+12 bps` | `+2.77%` | `2.16%` |
| **10Y** | **`5.03%`** | `4.92%` | `+11 bps` | `+2.86%` | `2.17%` |
| **20Y** | **`5.45%`** | `5.33%` | `+12 bps` | `+3.11%` | `2.34%` |
| **30Y** | **`5.42%`** | `5.29%` | `+13 bps` | `+3.26%` | `2.16%` |

> **ICE BofA Corporate Credit Curves (FRED, as of `2026-12-22`):** Broad market benchmark curves across credit tiers (distinct from issuer-specific secondary TRACE trades). `BBB–AAA Quality Spread`: `+74 bps` | `CCC–BB HY Dispersion`: `+1,130 bps`

| Credit Tier (ICE BofA) | OAS (bps) | 7D OAS $\Delta$ | Effective Yield (%) |
| :--- | :---: | :---: | :---: |
| **AAA Investment Grade** | **`48 bps`** | `-3 bps` | **`5.65%`** |
| **AA Investment Grade** | **`68 bps`** | `-6 bps` | **`5.74%`** |
| **Single-A Investment Grade** | **`80 bps`** | `-5 bps` | **`5.80%`** |
| **BBB Investment Grade (IG Floor)** | **`122 bps`** | `-6 bps` | **`6.21%`** |
| **Broad IG Corporate Master** | **`97 bps`** | `-6 bps` | **`5.97%`** |
| **BB High Yield (Cross-Over)** | **`211 bps`** | `-30 bps` | **`6.96%`** |
| **Single-B High Yield** | **`399 bps`** | `-38 bps` | **`8.82%`** |
| **CCC & Lower (Distressed Tail)** | **`1,341 bps`** | `-29 bps` | **`18.17%`** |
| **Broad High Yield Master** | **`358 bps`** | `-33 bps` | **`8.41%`** |

</details>

<details markdown="1">
<summary>🪙 <b>Metals, Miners &amp; Dollar Cross-Asset Radar (GDX/GLD `0.2330` | DXY `106.37` | Gold/WTI `44.5x` | GSR `87.3x` — Click to Expand)</b></summary>

> **Daily Cross-Asset Metals Pulse (As of `2026-12-23`):** Policy Fork: 🟡 Tightening / Strong-USD Caution (`2015` Policy Archetype) | 5D Control: 🔴 Tailwind Rejection (Gold ↓ despite DXY ↓)

| Cross-Asset Metric | Live Reading | Regime &amp; Institutional Context |
| :--- | :---: | :--- |
| **`GDX / GLD` (Miners vs. Bullion)** | **`0.2330`** | ⚪ Above `200D` avg (`0.2200`) (`GDX $77.18` / `GLD $331.31`); 5D ratio change `+3.01%` (passive context; `HYP-04`/`HYP-06` miner gates retired). |
| **`GDX / SPY` (`20D` Equity-Beta Filter)** | **`+5.83%`** | ⚪ Outperforming `SPY` (20D) — passive equity-beta diagnostic (miners carry equity-drawdown and dilution drag; not a Gold buy/sell gate). |
| **`DXY` vs. `200W` SMA &amp; Control** | **`106.37`** | ⚪ Strong-USD Regime (Above `200W`) vs. `200W SMA 102.15` (`+4.13%`); 5D `DXY` `-0.23%` vs. `GLD` `-1.13%` → 🔴 Tailwind Rejection (Gold ↓ despite DXY ↓). |
| **`Gold × DXY` (FX-Adjusted Demand)** | **`352.41`** | Non-USD gold demand (`GLD × DXY / 100`, units `FX/oz`): 5D `-1.36%`, 20D `+4.31%`. |
| **Rolling `252D` OLS Betas (`GDX`)** | vs GLD `+1.53x` (`r=+0.88`); vs DXY `-4.81x` (`r=-0.49`) | Trailing `252D` OLS daily-return betas; 5D realized miner-to-gold torque: `-1.64x`. |
| **`Gold / WTI` (`GC=F / CL=F` Energy Margin)** | **`44.5x`** | Miner fuel-margin proxy (`GC=F $3,618.60` / `CL=F $81.29`); 20D ratio `+2.54%`. |
| **`Gold / Silver Ratio` (`GC=F / SI=F`)** | **`87.3x`** | ⚪ Elevated + Rising Real Yields (`DFII10 > 200D` — passive barometer; 20Y `HYP-45` audit showed cheap Silver lagged Gold `-5.80%/yr`) (`GC=F $3,618.60` / `SI=F $41.46`); `DFII10 +2.86%` vs. `200D +2.38%`; 20D ratio `-0.13%`. |

| Formula / Guardrail | Why This Metric (Not Raw `GLD / DXY` or `GDX / DXY`) |
| :--- | :--- |
| **Dimensional FX Hygiene (`Gold × DXY`)** | Gold is quoted in `USD/oz` while `DXY` is `FX/USD`. Dividing `GLD / DXY` produces squared-dollar units (`USD² / (oz·FX)`) that double-count dollar moves and mute simultaneous `Gold ↑ + DXY ↑` strength. Multiplying `GLD × DXY / 100` cancels `USD` to isolate non-USD global demand. |
| **Strong-USD Co-Rally Reality (`HYP-35` Retired)** | Over 20 years (`2007–2026`), Gold compounded `+10.26%/yr` during Strong-USD weeks (`DXY > 200W`) vs. `+6.41%/yr` during Weak-USD weeks (`28.5%` 13W co-rally rate), and locking Gold out when `DXY >= 200W` caused `5.88%/yr` drag. Treat `DXY` strictly as FX context, never a bearish Gold gate; miner ratios (`HYP-04`/`HYP-06`) are likewise passive context only. |
| **Energy Margin (`GC=F / CL=F`) Caveat** | Falling crude lowers mine diesel/power `AISC` costs alongside gold rebounds—expanding producer FCF from both ends—unless plunging oil signals recessionary contraction where miners trade as equities first and gold second. |
| **Spot GSR (`GC=F / SI=F`) Discipline (`HYP-45` Retired)** | Computed strictly from spot futures (`GC=F / SI=F`, never fee-decayed `GLD / SLV`). Our 20-year causal `HYP-45` audit (`1,032` weeks) falsified cheap-Silver rotation: even when `DFII10 <= 200D`, cheap Silver trailed Gold by `-3.59%/yr` (`+11.7%` vs. `+15.3%`), whereas rich Silver (`< 55`) under rising real yields averaged `-24.9%/yr`. Treat GSR strictly as a non-directional risk barometer, never a Silver-over-Gold buy trigger. |

</details>

🚨 **MACRO CATALYST COUNTDOWN:** 📅 in 15 Days: **Non-Farm Payrolls (NFP) & Unemployment** (2027-01-08) | 📅 in 20 Days: **Core CPI Inflation Data** (2027-01-13)

<details markdown="1">
<summary>📅 <b>Macro Event Radar: 45-Day IV Catalyst Breakdown (Click to Expand Table)</b></summary>

> **The Mechanics of Macro IV (Why Options Desks Care):**
> Heading into high-impact catalysts (FOMC, CPI, OPEX, QRA), market participants aggressively buy option protection, driving Implied Volatility (IV) to expand. The moment uncertainty is resolved, volatility collapses into an immediate **IV Crush**.
> For deep-value allocators, major macro catalysts create temporary liquidity air pockets—driving panic mispricings that fill our deterministic limit order tranches.

| Date | Catalyst Event | Countdown | Impact Tier | Options IV Reaction (Transmission Mechanism) |
| :--- | :--- | :---: | :---: | :--- |
| **2027-01-08** | Non-Farm Payrolls (NFP) & Unemployment | 📅 in 15 Days | ⚡ High | Labor market health gauge; sets recession vs soft-landing trajectory and front-end rate curve. |
| **2027-01-13** | Core CPI Inflation Data | 📅 in 20 Days | 🔥 Critical | Primary Fed inflation anchor; upside surprise drives yield spike & equity multiple compression. |
| **2027-01-14** | PPI Wholesale Inflation | 📅 in 21 Days | ⚡ High | Upstream wholesale pricing; leading indicator for corporate gross margin compression. |
| **2027-01-15** | Monthly OPEX | 📅 in 22 Days | 🔥 Critical | Dealer gamma expiry; unpinning of major strike magnets & synthetic delta hedge rebalancing. |
| **2027-01-27** | FOMC Rate Decision & Press Conference | 📅 in 34 Days | 🔥 Critical | Policy statement at 2:00 PM ET resets discount rate; post-decision press conference (2:30 PM ET) drives rapid IV crush. |
| **2027-02-03** | Treasury Quarterly Refunding Announcement (QRA) | 📅 in 41 Days | 🔥 Critical | Treasury auction supply shock; coupon supply drains dealer liquidity & term premium surges. |
| **2027-02-05** | Non-Farm Payrolls (NFP) & Unemployment | 📅 in 43 Days | ⚡ High | Labor market health gauge; sets recession vs soft-landing trajectory and front-end rate curve. |

</details>

<details markdown="1">
<summary>📘 <b>Section 0 Methodology & Provenance: CIK-Deduped Total US Market Cap, Liquidity Ratios & VRP Climate (Click to Expand)</b></summary>

> **Why CIK-Deduplication Matters (`$5T+` Double-Count Prevention):** Nasdaq's public equity screener reports combined company market capitalization across dual-class share classes (e.g., `GOOGL` and `GOOG`, `BRK-A` and `BRK-B`). Summing raw ticker rows double-counts mega-cap dual-class issuers. Anchoring strictly to **1 primary common ticker per SEC `CIK`** from `master_universe.sqlite` eliminates share-class double-counting while excluding ETFs and foreign `20-F` ADRs. Split-diverged issuers (`VER-1`: `> 15%` price-matched share-count divergence, `SEC Shares × Nasdaq Price` vs. `Nasdaq MCap`) use Nasdaq's split-adjusted market cap for the aggregate total while split-day return anomalies (`|pct_change| > 90%`) are excluded from the 1D dollar-flow sum. Because Nasdaq's public screener API reflects prior-close / delayed screener snapshots rather than live intraday RTH prints, 1D flow is labeled truthfully as a screener snapshot.

$$\Delta \$_{1\text{d}} = \sum_{i \in \text{CIK}} \left( M_{i,\text{curr}} - \frac{M_{i,\text{curr}}}{1 + r_{i,1\text{d}}} \right), \qquad \text{Buffett Indicator} = \frac{\sum M_{i,\text{curr}}}{\text{Nominal US GDP (FRED GDP)}}$$

| Metric | Exact Formula / Rule | Primary `$0/mo` Origin |
| :--- | :--- | :--- |
| **Total US Equity MCap** | Sum of `market_cap_nasdaq` across unique SEC `CIK`s (`4,037` / `5,309` covered; `0` dup CIKs dropped) | SEC EDGAR `company_tickers.json` + Nasdaq Public Screener |
| **1D Dollar Flow** | Exact prior-close inversion $M_{\text{curr}} / (1 + r_{1\text{d}})$; `1` split-day outliers (`abs(r) > 90%`) excluded | Nasdaq Screener `pctchange` / `netchange` (`Prior Close / Delayed Screener Snapshot (Nasdaq Public Screener)`) |
| **Buffett Indicator** | Total CIK-Deduped US MCap divided by Quarterly SAAR Nominal GDP | FRED Series `GDP` (Billions USD, SAAR) |
| **FINRA Margin `% MCap`** | FINRA Rule 4521(d) Customer Margin Debit Balances divided by Total US MCap | FINRA Margin Statistics (`~3-week` monthly publication lag) |
| **Fed Net Liquidity `% MCap`** | $(\text{WALCL} - \text{TGA} - \text{ON RRP}) / \text{Total US MCap}$ | Federal Reserve H.4.1 via FRED (`WALCL`, `WTREGEN`, `RRPONTSYD`) |
| **Volatility Slope (`VIX / VIX3M`)** | 30-day `VIX` divided by 3-month `VIX3M`: `< 0.98x` = **Calm Slope — Contango** (near-term crash insurance is cheaper than 3-month, normal market); `0.98–1.05x` = **Flat / Watchful**; `>= 1.05x` = **Near-Term Stress — Backwardation** (traders paying up for immediate crash protection). | CBOE `^VIX` & `^VIX3M` (Prior Close) |
| **Options Climate (`VRP`)** | $\text{VRP} = \text{IV}_{\sim 30\text{D ATM}} - \text{RV}_{20\text{D}}$ using standard Call+Put average ATM IV nearest `30 DTE` (`14–45 DTE`); flags `VIX < 15` low-vol Vomma tail-convexity risk | Schwab OPRA `SPY` Chain (`Live OPRA` during RTH / `Prior Settlement` off-hours; `VIX` fallback explicitly labeled if offline) |
| **Daily Market Read (Top Narrative)** | Pure Layer-3 deterministic prose synthesis (`strategies/daily_market_read.py`) combining Surface Tape vs. Trend, Options/Credit/Macro Plumbing, and Objective Gate Posture with zero hardcoded figures or LLM calls | Derived strictly from Sections 0–2 live inputs (educational regime diagnostics only) |

</details>

---

## Section 1: `SPY` Structural Levels & Regime Command Card (`$0`)

> **📡 Data Clocks:** **Equity/Macro Trend Gates:** `Prior Close 2026-12-23` · **OPRA Options/GEX:** `Live OPRA` (`LIVE RTH` — Regular Trading Hours (04:46 HST / 09:46 EST); live two-sided equity & OPRA quotes.)  
> *Computed directly from `models/tactical_dip_model.py` (completed-session bars) + `models/gex_engine.py` (Schwab OPRA chain).*

| `SPY` Spot & Regime | Structural Levels (`200D` / `100W`) | Regime Gates (`T1 / T2 / T3`) | `VIX` Peak De-Escalation | `SPY` Dealer GEX & OpEx | `SPY` `VRP` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **$734.44** *(Prior Close 2026-12-23)*<br>52W DD: `-5.7%` · `HOLIDAY_THIN_BOOK_WAIT` | 200D: **$736.72** (`-0.3%`)<br>100W: **$674.01** (`+9.0%`) · Mid-Week (Wait Fri) | T1 (20%): 🔴 VETOED<br>T2 (50%): 🔴 VETOED · T3 (30%): 🟡 LOCKED | **🟢 CONFIRMED**<br>VIX/3M: `0.82x` · HY OAS: `358 bps` | Live Spot **$738.07** · ZGL: **$708.58** *(Live OPRA)*<br>Put $720.00 / Call $750.00 · OpEx `2027-01-15` | IV 10.8% (29D) vs RV 20.9% (`-10.1%`) |

### 🪙 Companion Macro Safety Strip: Gold (`100W` + `HYP-16`) & Cash T-Bill Ladder

| Gold (`GLD` / `100W SMA`) | `HYP-16` 2-Leg Secular Trap | Gold Gates (`Scout / Scale`) | `1M` T-Bill | `3M` (`13W`) T-Bill | `6M` T-Bill | State-Tax-Free HYSA Eq (`11%` State) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **$331.31** vs `$362.66` (🔴 Below 100W) | **🚨 ACTIVE (2013 Trap)** (`Gold/SPY` Below 100W) | 🔴 BELOW 100W / 🔴 BELOW 100W | `4.35%` | **`4.46%`** | `4.66%` | **`5.01%`** |

> **🧭 Regime & Plumbing Context:** ⚠️ **Dec/Jan Unpin Window** (Monthly OpEx `2027-01-15` · VIXOpEx `2027-01-20`) · ⚠️ **Holiday Half-Day** · CCC OAS `1,341 bps` / Yield `18.17%` · BAA10Y `158.0 bps` (Below 200D `159.2 bps`) · QQQ `-10.8%` · RV `29.4%` / IWM `-12.6%` · RV `19.6%`

> **🚨 Active Tactical Vetoes:** Scheduled holiday half-day session — holiday VIX decay artifact & thin order book.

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

> **Dual-Lane Screen (`Rule 15` Downstream Consumer):** **Lane A (Fortress Compounders & Net-Cash Value):** `15` · **Lane B (Rate-Anchored Quality Leaders on Pullback, Floor `max(2.50%, 0.75 × 4.46% 13W T-Bill) = 3.34% (≤ 29.9x Owner FCF)`):** `10`  
> **Condition Flag Breakdown:** `🟢 7 In Zone · VRP > 0 · Liquid Opts` · `🟠 17 In Zone · Vol/Opts/Audit Flag` · `🟡 0 Above Zone` · `🚫 1 Earnings Window`

| Ticker | Condition Flag | Spot & Value Floor | Chart & Support Zone | Earnings & Window | Vol & Options Book | Smart Money (`$0`) | Structural Levels |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`LRN`** (`Lane A · 3A`)<br>*Stride, Inc. · 0.00%* | **🟢 IN ZONE · VRP > 0 · LIQUID OPTS** | **$82.14** *(ZG IV $133.62, +63%)*<br>OwnFCF `13.9%` · Pio `7/9` · Alt `5.2` | **-20.8%** off 52W · < 200D ($85.39)<br>Zone: $77.40–$85.39 *(100W $105.39)* | **Jan 26 (33d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`22 DTE`) | **IV 31.4% / RV 28.1% (`+3.3%` VRP)**<br>Liquid Opts (OI 2,227) · Live RTH | Form4 `+$49.91M` (`7P`) · `13D:1`<br>FINRA SI: `19.7%` (+20.0%) | ATR: T2 `$79.77` / T3 `$77.40`<br>Put/Call Wall `$80.00` / `$85.00` *(2nd tell)* |
| **`INTU`** (`Lane A · 3A`)<br>*INTUIT INC. · +2.17%* | **🟢 IN ZONE · VRP > 0 · LIQUID OPTS** | **$285.06** *(ZG IV $290.57, +2%)*<br>OwnFCF `9.4%` · Pio `7/9` · Alt `4.5` | **-58.0%** off 52W · < 200D ($331.90)<br>Zone: $265.46–$290.57 *(100W $510.22)* | **Feb 25 (63d)** *(Confirmed)*<br>Clean Exp: Jan 22 (`29 DTE`) | **IV 40.5% / RV 22.6% (`+17.9%` VRP)**<br>Liquid Opts (OI 254) · Live RTH | Form4 `-$130.10M` (`1P`) · `13G:2`<br>FINRA SI: `3.0%` (-4.8%) | ATR: T2 `$275.26` / T3 `$265.46`<br>Put/Call Wall `$280.00` / `$290.00` *(2nd tell)* |
| **`BKNG`** (`Lane B`)<br>*Booking Holdings Inc. · +1.14%* | **🟢 IN ZONE · VRP > 0 · LIQUID OPTS** | **$152.95** *(ZG IV $135.20, -12%)*<br>FCF* `8.1%` · Pio `NR` · Alt `6.1` | **-30.7%** off 52W · < 200D ($171.56)<br>Zone: $142.55–$171.56 *(100W $190.44)* | **Feb 24 (62d)** *(Confirmed)*<br>Clean Exp: Jan 22 (`29 DTE`) | **IV 34.5% / RV 30.9% (`+3.6%` VRP)**<br>Liquid Opts (OI 309) · Live RTH | Form4 `-$52.11M` · `13G:2`<br>FINRA SI: `2.1%` (+1.6%) | ATR: T2 `$147.75` / T3 `$142.55`<br>Put/Call Wall `$152.00` / `$154.00` *(2nd tell)* |
| **`CTSH`** (`Lane B`)<br>*COGNIZANT TECHNOLOGY SOLUT… · +0.95%* | **🟢 IN ZONE · VRP > 0 · LIQUID OPTS** | **$60.29** *(ZG IV $54.04, -10%)*<br>OwnFCF `8.1%` · Pio `7/9` · Alt `5.2` | **-30.7%** off 52W · > 200D ($56.99)<br>Zone: $55.97–$73.98 *(100W $68.00)* | **Feb 03 (41d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`22 DTE`) | **IV 34.9% / RV 29.5% (`+5.3%` VRP)**<br>Liquid Opts (OI 11,891) · Live RTH | Form4 `-$4.01M` (`1P`) · `13G:6`<br>FINRA SI: `6.1%` (+35.5%) | ATR: T2 `$58.13` / T3 `$55.97`<br>Put/Call Wall `$60.00` / `$62.50` *(2nd tell)* |
| **`LII`** (`Lane B`)<br>*LENNOX INTERNATIONAL INC · +0.28%* | **🟢 IN ZONE · VRP > 0 · LIQUID OPTS** | **$353.22** *(ZG IV $211.44, -40%)*<br>OwnFCF `6.7%` · Pio `5/9` · Alt `5.7` | **-39.9%** off 52W · < 200D ($438.31)<br>Zone: $331.14–$438.31 *(100W $503.49)* | **Feb 03 (41d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`22 DTE`) | **IV 34.8% / RV 33.0% (`+1.8%` VRP)**<br>Liquid Opts (OI 293) · Live RTH | Form4 `-$1.47M` · `13G:5`<br>FINRA SI: `6.0%` (-24.1%) | ATR: T2 `$342.18` / T3 `$331.14`<br>GEX omitted *(OI 1,091)* |
| **`WSM`** (`Lane B`)<br>*WILLIAMS SONOMA INC · +0.49%* | **🟢 IN ZONE · VRP > 0 · LIQUID OPTS** | **$178.29** *(ZG IV $110.78, -38%)*<br>OwnFCF `5.7%` · Pio `4/9` · Alt `6.7` | **-35.0%** off 52W · < 200D ($215.96)<br>Zone: $165.59–$215.96 *(100W $197.14)* | **Mar 17 (83d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`22 DTE`) | **IV 35.8% / RV 30.3% (`+5.5%` VRP)**<br>Liquid Opts (OI 1,913) · Live RTH | Form4 `NR` · `13G:7`<br>FINRA SI: `5.5%` (+9.4%) | ATR: T2 `$171.94` / T3 `$165.59`<br>GEX omitted *(OI 5,692)* |
| **`NXT`** (`Lane B`)<br>*Nextpower Inc. · +0.58%* | **🟢 IN ZONE · VRP > 0 · LIQUID OPTS** | **$75.66** *(ZG IV $41.07, -46%)*<br>OwnFCF `4.0%` · Pio `3/9` · Alt `4.7` | **-53.6%** off 52W · < 200D ($101.15)<br>Zone: $68.78–$101.15 *(100W $84.06)* | **Jan 27 (34d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`22 DTE`) | **IV 56.9% / RV 56.2% (`+0.6%` VRP)**<br>Liquid Opts (OI 9,412) · Live RTH | Form4 `-$48.54M` · `13G:8`<br>FINRA SI: `7.3%` (+2.8%) | ATR: T2 `$72.22` / T3 `$68.78`<br>Put/Call Wall `$70.00` / `$90.00` *(2nd tell)* |
| **`M`** (`Lane A · 3A`)<br>*Macy's, Inc. · +0.05%* | **🟠 IN ZONE · VRP < 0** | **$18.25** *(ZG IV $42.51, +133%)*<br>OwnFCF `28.4%` · Pio `7/9` · Alt `2.6` | **-31.4%** off 52W · < 200D ($21.90)<br>Zone: $16.87–$21.90 *(100W $18.58)* | **Mar 17 (83d)** *(Confirmed)*<br>Clean Exp: Jan 29 (`36 DTE`) | **IV 37.9% / RV 70.9% (`-32.9%` VRP)**<br>Liquid Opts (OI 321) · Live RTH | Form4 `-$4.34M` · `13G:6`<br>FINRA SI: `11.9%` (-12.1%) | ATR: T2 `$17.56` / T3 `$16.87`<br>Put/Call Wall `$18.00` / `$20.00` *(2nd tell)* |
| **`STRT`** (`Lane A · 3B`)<br>*STRATTEC SECURITY CORP · +0.09%* | **🟠 IN ZONE · THIN/NO OPTS** | **$57.05** *(ZG IV $127.69, +124%)*<br>OwnFCF `15.4%` · Pio `9/9` · Alt `4.6` | **-38.7%** off 52W · < 200D ($72.42)<br>Zone: $53.43–$72.42 *(100W $66.59)* | **Feb 04 (42d)** *(Confirmed)*<br>No Listed Opts | **IV NR / RV 38.3% (`NR` VRP)**<br>No Listed Opts · Live RTH | Form4 `+$286K` (`3P`) · `13D:1`<br>FINRA SI: `7.4%` (+2.3%) | ATR: T2 `$55.24` / T3 `$53.43`<br>No Listed Opts |
| **`SIG`** (`Lane A · 3A`)<br>*SIGNET JEWELERS LTD · -0.32%* | **🟠 IN ZONE · VRP < 0** | **$97.44** *(ZG IV $129.55, +33%)*<br>OwnFCF `13.8%` · Pio `8/9` · Alt `3.3` | **-24.6%** off 52W · > 200D ($94.62)<br>Zone: $85.82–$109.87 *(100W $85.82)* | **Mar 18 (84d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`22 DTE`) | **IV 44.1% / RV 44.4% (`-0.2%` VRP)**<br>Liquid Opts (OI 3,437) · Live RTH | Form4 `-$863K` · `13D:1`<br>FINRA SI: `10.2%` (-19.9%) | ATR: T2 `$93.13` / T3 `$88.82`<br>Put/Call Wall `$95.00` / `$110.00` *(2nd tell)* |
| **`LEA`** (`Lane A · 3A`)<br>*LEAR CORP · +0.07%* | **🟠 IN ZONE · VRP < 0** | **$101.69** *(ZG IV $96.39, -5%)*<br>OwnFCF `13.0%` · Pio `6/9` · Alt `2.7` | **-32.4%** off 52W · < 200D ($124.18)<br>Zone: $96.15–$124.18 *(100W $112.05)* | **Feb 04 (42d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`22 DTE`) | **IV 28.4% / RV 35.9% (`-7.5%` VRP)**<br>Thin Opts (OI 144) · Live RTH | Form4 `-$15.53M` · `13G:3`<br>FINRA SI: `7.8%` (+11.8%) | ATR: T2 `$98.92` / T3 `$96.15`<br>GEX omitted *(OI 436)* |
| **`UEIC`** (`Lane A · 3B`)<br>*UNIVERSAL ELECTRONICS INC · +6.31%* | **🟠 IN ZONE · THIN/NO OPTS** | **$4.55** *(ZG IV $6.96, +53%)*<br>OwnFCF `11.4%` · Pio `8/9` · Alt `2.9` | **-35.7%** off 52W · < 200D ($4.69)<br>Zone: $4.01–$4.69 *(100W $5.05)* | **Mar 11 (77d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`22 DTE`) | **IV 63.4% / RV 45.6% (`+17.8%` VRP)**<br>Thin Opts (OI 0) · Live RTH | Form4 `-$5.48M` · `13D:3`<br>FINRA SI: `1.4%` (-0.1%) | ATR: T2 `$4.28` / T3 `$4.01`<br>GEX omitted *(OI 4)* |
| **`PYPL`** (`Lane A · 3A`)<br>*PayPal Holdings, Inc. · +1.49%* | **🟠 IN ZONE · VRP < 0** | **$57.26** *(ZG IV $68.36, +19%)*<br>OwnFCF `11.2%` · Pio `8/9` · Alt `1.9` | **-8.7%** off 52W · > 200D ($51.82)<br>Zone: $54.20–$68.36 *(100W $59.75)* | **Feb 02 (40d)** *(Confirmed)*<br>Clean Exp: Jan 22 (`29 DTE`) | **IV 24.7% / RV 28.1% (`-3.4%` VRP)**<br>Liquid Opts (OI 520) · Live RTH | Form4 `-$6.39M` (`1P`) · `13G:4`<br>FINRA SI: `3.5%` (-0.6%) | ATR: T2 `$55.73` / T3 `$54.20`<br>Put/Call Wall `$55.00` / `$60.00` *(2nd tell)* |
| **`ADBE`** (`Lane A · 3A`)<br>*ADOBE INC. · +2.03%* | **🟠 IN ZONE · VRP < 0** | **$209.23** *(ZG IV $246.99, +18%)*<br>OwnFCF `10.5%` · Pio `7/9` · Alt `6.7` | **-41.8%** off 52W · < 200D ($240.76)<br>Zone: $193.31–$240.76 *(100W $308.76)* | **Mar 11 (77d)** *(Confirmed)*<br>Clean Exp: Jan 22 (`29 DTE`) | **IV 32.9% / RV 34.0% (`-1.1%` VRP)**<br>Liquid Opts (OI 570) · Live RTH | Form4 `-$48.78M` (`1P`) · `13G:5`<br>FINRA SI: `4.6%` (-1.6%) | ATR: T2 `$201.27` / T3 `$193.31`<br>Put/Call Wall `$200.00` / `$210.00` *(2nd tell)* |
| **`DECK`** (`Lane A · 3A`)<br>*DECKERS OUTDOOR CORP · +0.17%* | **🟠 IN ZONE · VRP < 0** | **$75.50** *(ZG IV $91.09, +21%)*<br>OwnFCF `10.0%` · Pio `6/9` · Alt `7.5` | **-38.3%** off 52W · < 200D ($93.83)<br>Zone: $70.40–$91.09 *(100W $103.46)* | **Jan 28 (35d)** *(Confirmed)*<br>Clean Exp: Jan 22 (`29 DTE`) | **IV 33.8% / RV 38.7% (`-4.9%` VRP)**<br>Liquid Opts (OI 509) · Live RTH | Form4 `-$1.05M` · `13G:5`<br>FINRA SI: `8.1%` (-1.4%) | ATR: T2 `$72.95` / T3 `$70.40`<br>Put/Call Wall `$75.00` / `$80.00` *(2nd tell)* |
| **`DFIN`** (`Lane A · 3A`)<br>*Donnelley Financial Soluti… · +1.48%* | **🟠 IN ZONE · THIN/NO OPTS** | **$59.69** *(ZG IV $63.40, +6%)*<br>OwnFCF `9.9%` · Pio `6/9` · Alt `5.1` | **-17.1%** off 52W · > 200D ($50.12)<br>Zone: $51.18–$61.23 *(100W $51.18)* | **Feb 17 (55d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`22 DTE`) | **IV 45.0% / RV 30.6% (`+14.4%` VRP)**<br>Thin Opts (OI 10) · Live RTH | Form4 `-$12.96M` (`3P`) · `13G:5`<br>FINRA SI: `3.0%` (-4.5%) | ATR: T2 `$57.64` / T3 `$55.59`<br>GEX omitted *(OI 23)* |
| **`CRUS`** (`Lane A · 3A`)<br>*CIRRUS LOGIC, INC. · +0.17%* | **🟠 IN ZONE · VRP < 0** | **$109.22** *(ZG IV $114.20, +5%)*<br>OwnFCF `8.2%` · Pio `8/9` · Alt `10.4` | **-39.5%** off 52W · < 200D ($134.60)<br>Zone: $102.46–$114.20 *(100W $122.08)* | **Feb 02 (40d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`22 DTE`) | **IV 33.6% / RV 43.6% (`-10.0%` VRP)**<br>Thin Opts (OI 109) · Live RTH | Form4 `-$12.70M` · `13G:3`<br>FINRA SI: `7.0%` (-2.9%) | ATR: T2 `$105.84` / T3 `$102.46`<br>GEX omitted *(OI 671)* |
| **`EGAN`** (`Lane A · 3B`)<br>*EGAIN Corp · +2.16%* | **🟠 IN ZONE · THIN/NO OPTS** | **$4.73** *(ZG IV $6.79, +44%)*<br>OwnFCF `7.5%` · Pio `8/9` · Alt `-0.3` | **-58.9%** off 52W · < 200D ($6.67)<br>Zone: $4.11–$6.67 *(100W $7.37)* | **Feb 02 (40d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`22 DTE`) | **IV 104.3% / RV 65.9% (`+38.4%` VRP)**<br>Thin Opts (OI 0) · Live RTH | Form4 `-$240K` · `13G:1`<br>FINRA SI: `5.0%` (+15.1%) | ATR: T2 `$4.42` / T3 `$4.11`<br>GEX omitted *(OI 20)* |
| **`CODA`** (`Lane A · 3B`)<br>*Coda Octopus Group, Inc. · +2.56%* | **🟠 IN ZONE · THIN/NO OPTS** | **$9.22** *(ZG IV $8.35, -9%)*<br>OwnFCF `5.3%` · Pio `7/9` · Alt `10.9` | **-46.6%** off 52W · < 200D ($10.45)<br>Zone: $8.54–$10.45 *(100W $9.33)* | **Jan 28 (35d)** *(Confirmed)*<br>No Listed Opts | **IV NR / RV 36.9% (`NR` VRP)**<br>No Listed Opts · Live RTH | Form4 `-$1.32M` · `13G:2`<br>FINRA SI: `2.3%` (+24.0%) | ATR: T2 `$8.88` / T3 `$8.54`<br>No Listed Opts |
| **`WSO`** (`Lane B`)<br>*WATSCO INC · -0.41%* | **🟠 IN ZONE · THIN/NO OPTS** | **$277.89** *(ZG IV $186.63, -33%)*<br>OwnFCF `5.9%` · Pio `5/9` · Alt `6.5` | **-39.5%** off 52W · < 200D ($347.83)<br>Zone: $256.97–$347.83 *(100W $391.63)* | **Feb 16 (54d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`22 DTE`) | **IV 33.3% / RV 32.4% (`+0.9%` VRP)**<br>Thin Opts (OI 101) · Live RTH | Form4 `-$2.97M` · `13G:7`<br>FINRA SI: `NR` | ATR: T2 `$267.43` / T3 `$256.97`<br>GEX omitted *(OI 438)* |
| **`FIX`** (`Lane B`)<br>*COMFORT SYSTEMS USA INC · -0.38%* | **🟠 IN ZONE · 🔬 VERIFY 10-K** | **$1,203.30** *(ZG IV $834.27, -31%)*<br>OwnFCF `5.7%` · Pio `7/9` · Alt `5.4` `🔬` | **-42.0%** off 52W · < 200D ($1,580.02)<br>Zone: $1,077.37–$1,580.02 *(100W $1,077.37)* | **Feb 18 (56d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`22 DTE`) | **IV 48.7% / RV 53.5% (`-4.8%` VRP)**<br>Liquid Opts (OI 1,660) · Live RTH | Form4 `-$43K` · `13G:7`<br>FINRA SI: `3.9%` (+57.8%) | ATR: T2 `$1,153.42` / T3 `$1,103.54`<br>GEX omitted *(OI 3,468)* |
| **`CMI`** (`Lane B`)<br>*CUMMINS INC · +0.52%* | **🟠 IN ZONE · VRP < 0** | **$454.66** *(ZG IV $251.99, -45%)*<br>OwnFCF `5.5%` · Pio `NR` · Alt `4.3` | **-38.4%** off 52W · < 200D ($577.34)<br>Zone: $430.34–$577.34 *(100W $479.55)* | **Feb 04 (42d)** *(Confirmed)*<br>Clean Exp: Jan 15 (`22 DTE`) | **IV 28.7% / RV 33.9% (`-5.2%` VRP)**<br>Liquid Opts (OI 1,335) · Live RTH | Form4 `-$27.65M` (`1P`) · `13G:5`<br>FINRA SI: `2.9%` (-9.0%) | ATR: T2 `$442.50` / T3 `$430.34`<br>GEX omitted *(OI 2,649)* |
| **`ON`** (`Lane B`)<br>*ON SEMICONDUCTOR CORP · +0.55%* | **🟠 IN ZONE · VRP < 0** | **$69.70** *(ZG IV $42.20, -40%)*<br>OwnFCF `5.4%` · Pio `4/9` · Alt `4.6` | **-48.3%** off 52W · < 200D ($82.87)<br>Zone: $62.40–$82.87 *(100W $64.25)* | **Feb 08 (46d)** *(Confirmed)*<br>Clean Exp: Jan 29 (`36 DTE`) | **IV 53.1% / RV 71.4% (`-18.4%` VRP)**<br>Liquid Opts (OI 312) · Live RTH | Form4 `-$19.28M` · `13G:5`<br>FINRA SI: `7.5%` (+1.1%) | ATR: T2 `$66.05` / T3 `$62.40`<br>Put/Call Wall `$65.00` / `$75.00` *(2nd tell)* |
| **`VRT`** (`Lane B`)<br>*Vertiv Holdings Co · -0.15%* | **🟠 IN ZONE · 🔬 VERIFY 10-K** | **$186.69** *(ZG IV $92.23, -51%)*<br>OwnFCF `4.3%` · Pio `5/9` · Alt `5.1` `🔬` | **-50.9%** off 52W · < 200D ($265.10)<br>Zone: $163.99–$265.10 *(100W $192.17)* | **Feb 10 (48d)** *(Confirmed)*<br>Clean Exp: Jan 22 (`29 DTE`) | **IV 52.1% / RV 77.6% (`-25.5%` VRP)**<br>Liquid Opts (OI 570) · Live RTH | Form4 `-$130.29M` · `13G:4`<br>FINRA SI: `3.7%` (+30.2%) | ATR: T2 `$175.34` / T3 `$163.99`<br>Put/Call Wall `$180.00` / `$230.00` *(2nd tell)* |
| **`RAVE`** (`Lane A · 3B`)<br>*RAVE RESTAURANT GROUP, INC… · +7.05%* | **🚫 EARNINGS WINDOW** | **$2.43** *(ZG IV $4.02, +65%)*<br>OwnFCF `10.8%` · Pio `6/9` · Alt `11.6` | **-32.5%** off 52W · < 200D ($2.68)<br>Zone: $2.19–$2.68 *(100W $2.80)* | **Unconfirmed** *(Fail-Closed)*<br>Clean Exp: Jan 15 (`22 DTE`) | **IV 169.7% / RV 51.1% (`+118.5%` VRP)**<br>Thin Opts (OI 0) · Live RTH | Form4 `NR` · `13D:1`<br>FINRA SI: `0.5%` (+0.3%) | ATR: T2 `$2.31` / T3 `$2.19`<br>GEX omitted *(OI 451)* |

<details markdown="1">
<summary>🔍 <b>Comprehensive Per-Ticker Audit Table (25 Screened Issuers: SSR Archive, ROIC, SBC, Debt/FCF, ATR Levels, Ex-Div, Smart Money & Secondary GEX — Click to Expand)</b></summary>

> **Single-Stock Archive:** Existing per-ticker executive cards remain archived at [🗂️ Single Stock Directory](https://bobmahalo.github.io/Single-Stock-Scan/) (linked inline via `[SSR]` below where an archive card exists).  
> **Secondary Single-Stock GEX Disclaimer:** Put/Call Walls are displayed strictly for liquid high-OI chains (`wall OI >= 500`, `structural OI >= 2,000`) as a secondary microstructure tell. In single stocks, customer call buying and institutional put selling can invert Naive OI dealer gamma polarity.

| Ticker & Lane | ROIC (`5Y` / `TTM`) | SBC `% OCF` | Debt / FCF | OwnFCF vs. 13W T-Bill | `T1 / T2 / T3` ATR Levels | `30d ADDV` (`2%` Ref) | Ex-Div & Yield | Form 4 / 13D / FINRA SI Detail | 13F & Secondary GEX |
| :--- | :---: | :---: | :---: | :---: | :--- | :---: | :---: | :--- | :--- |
| **`LRN`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/LRN.html) | `16.5%` *(5Y)* | `4.5%` | Net Cash | `+9.49%` | T1 $82.14 · T2 $79.77 · T3 $77.40 | $62.00M (`$1.24M`) | `NR` | Form4 `+$49.91M` (`7P`) · SCHEDULE 13D (2026-11-10) · SI `19.7%` · DTC `9.2d` *(2-pt NYSE)* | Put `$80.00` / Call `$85.00` (OI `6,473`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`INTU`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/INTU.html) | `14.5%` *(5Y)* | `21.7%` | `0.4Y` | `+4.90%` | T1 $285.06 · T2 $275.26 · T3 $265.46 | $1.11B (`$22.17M`) | Jan 08 (`1.99%`) | Form4 `-$130.10M` (`1P`) · SCHEDULE 13G (2026-04-30) · SI `3.0%` · DTC `2.0d` · Streak `0` | Put `$280.00` / Call `$290.00` (OI `23,176`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`BKNG`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/BKNG.html) | `87.5%` *(5Y)* | `NR` *(unadj. FCF*)* | `0.5Y` | `+3.66%` | T1 $152.95 · T2 $147.75 · T3 $142.55 | $987.84M (`$19.76M`) | Mar 11 (`1.10%`) | Form4 `-$52.11M` · SCHEDULE 13G (2026-04-29) · SI `2.1%` · DTC `2.5d` · Streak `1` | Put `$152.00` / Call `$154.00` (OI `34,979`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`CTSH`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/CTSH.html) | `18.8%` *(5Y)* | `7.2%` | `0.3Y` | `+3.59%` | T1 $60.29 · T2 $58.13 · T3 $55.97 | $327.84M (`$6.56M`) | Feb 16 (`2.20%`) | Form4 `-$4.01M` (`1P`) · SCHEDULE 13G/A (2026-11-10) · SI `6.1%` · DTC `4.8d` · Streak `1` | Put `$60.00` / Call `$62.50` (OI `21,416`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`LII`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/LII.html) | `95.9%` *(5Y)* | `2.4%` | `2.4Y` | `+2.26%` | T1 $353.22 · T2 $342.18 · T3 $331.14 | $269.14M (`$5.38M`) | Dec 31 (`1.55%`) | Form4 `-$1.47M` · SCHEDULE 13G/A (2026-11-16) · SI `6.0%` · DTC `2.8d` *(2-pt NYSE)* | GEX omitted (OI `1,091`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`WSM`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/WSM.html) | `42.1%` *(5Y)* | `8.1%` | `0.4Y` | `+1.22%` | T1 $178.29 · T2 $171.94 · T3 $165.59 | $330.53M (`$6.61M`) | Jan 15 (`1.73%`) | Form4 `NR` · SCHEDULE 13G (2026-08-07) · SI `5.5%` · DTC `4.9d` *(2-pt NYSE)* | GEX omitted (OI `5,692`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`NXT`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/NXT.html) | `59.2%` *(5Y)* | `NR` *(5Y med)* | Net Cash | `-0.46%` | T1 $75.66 · T2 $72.22 · T3 $68.78 | $194.28M (`$3.89M`) | `NR` | Form4 `-$48.54M` · SCHEDULE 13G/A (2026-11-05) · SI `7.3%` · DTC `3.2d` · Streak `5` | Put `$70.00` / Call `$90.00` (OI `19,436`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`M`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/M.html) | `10.6%` *(5Y)* | `3.6%` | `3.1Y` | `+23.98%` | T1 $18.25 · T2 $17.56 · T3 $16.87 | $179.16M (`$3.58M`) | Mar 15 (`4.28%`) | Form4 `-$4.34M` · SCHEDULE 13G/A (2026-07-31) · SI `11.9%` · DTC `5.0d` *(2-pt NYSE)* | Put `$18.00` / Call `$20.00` (OI `116,128`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`STRT`** (Lane A · 3B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/STRT.html) | `7.5%` *(5Y)* | `7.1%` | Net Cash | `+10.99%` | T1 $57.05 · T2 $55.24 · T3 $53.43 | $3.11M (`$62K`) | `NR` | Form4 `+$286K` (`3P`) · SCHEDULE 13G/A (2026-12-04) · SI `7.4%` · DTC `5.5d` · Streak `1` | GEX omitted (OI `0`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`SIG`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/SIG.html) | `29.0%` *(5Y)* | `4.0%` | `1.7Y` | `+9.30%` | T1 $97.44 · T2 $93.13 · T3 $88.82 | $109.98M (`$2.20M`) | Jan 22 (`1.42%`) | Form4 `-$863K` · SCHEDULE 13G/A (2026-11-16) · SI `10.2%` · DTC `5.0d` *(2-pt NYSE)* | Put `$95.00` / Call `$110.00` (OI `15,426`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`LEA`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/LEA.html) | `11.2%` *(5Y)* | `NR` *(5Y med)* | `3.7Y` | `+8.53%` | T1 $101.69 · T2 $98.92 · T3 $96.15 | $62.24M (`$1.24M`) | Mar 09 (`3.10%`) | Form4 `-$15.53M` · SCHEDULE 13G (2026-04-30) · SI `7.8%` · DTC `6.5d` *(2-pt NYSE)* | GEX omitted (OI `436`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`UEIC`** (Lane A · 3B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/UEIC.html) | `-3.4%` *(5Y)* | `18.6%` | Net Cash | `+6.95%` | T1 $4.55 · T2 $4.28 · T3 $4.01 | $601K (`$12K`) | `NR` | Form4 `-$5.48M` · SCHEDULE 13D/A (2026-11-18) · SI `1.4%` · DTC `1.3d` · Streak `0` | GEX omitted (OI `4`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`PYPL`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/PYPL.html) | `20.9%` *(5Y)* | `13.8%` | `0.6Y` | `+6.73%` | T1 $57.26 · T2 $55.73 · T3 $54.20 | $537.89M (`$10.76M`) | Mar 04 (`1.01%`) | Form4 `-$6.39M` (`1P`) · SCHEDULE 13G/A (2026-07-29) · SI `3.5%` · DTC `2.9d` · Streak `0` | Put `$55.00` / Call `$60.00` (OI `174,565`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`ADBE`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/ADBE.html) | `58.2%` *(5Y)* | `19.2%` | `0.1Y` | `+6.00%` | T1 $209.23 · T2 $201.27 · T3 $193.31 | $1.12B (`$22.47M`) | `NR` | Form4 `-$48.78M` (`1P`) · SCHEDULE 13G (2026-08-07) · SI `4.6%` · DTC `4.4d` · Streak `0` | Put `$200.00` / Call `$210.00` (OI `56,601`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`DECK`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/DECK.html) | `84.0%` *(5Y)* | `4.1%` | Net Cash | `+5.53%` | T1 $75.50 · T2 $72.95 · T3 $70.40 | $338.48M (`$6.77M`) | `NR` | Form4 `-$1.05M` · SCHEDULE 13G (2026-11-13) · SI `8.1%` · DTC `2.7d` *(2-pt NYSE)* | Put `$75.00` / Call `$80.00` (OI `18,664`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`DFIN`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/DFIN.html) | `19.9%` *(5Y)* | `15.1%` | `0.6Y` | `+5.49%` | T1 $59.69 · T2 $57.64 · T3 $55.59 | $19.07M (`$381K`) | `NR` | Form4 `-$12.96M` (`3P`) · SCHEDULE 13G (2026-10-30) · SI `3.0%` · DTC `2.4d` *(2-pt NYSE)* | GEX omitted (OI `23`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`CRUS`** (Lane A · 3A) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/CRUS.html) | `19.7%` *(5Y)* | `14.2%` | Net Cash | `+3.75%` | T1 $109.22 · T2 $105.84 · T3 $102.46 | $78.99M (`$1.58M`) | `NR` | Form4 `-$12.70M` · SCHEDULE 13G (2026-04-29) · SI `7.0%` · DTC `4.8d` · Streak `0` | GEX omitted (OI `671`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`EGAN`** (Lane A · 3B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/EGAN.html) | `34.3%` *(5Y)* | `24.8%` | Net Cash | `+3.06%` | T1 $4.73 · T2 $4.42 · T3 $4.11 | $1.05M (`$21K`) | `NR` | Form4 `-$240K` · SCHEDULE 13G/A (2026-03-26) · SI `5.0%` · DTC `6.6d` · Streak `1` | GEX omitted (OI `20`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`CODA`** (Lane A · 3B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/CODA.html) | `10.3%` *(5Y)* | `1.5%` | Net Cash | `+0.84%` | T1 $9.22 · T2 $8.88 · T3 $8.54 | $629K (`$13K`) | `NR` | Form4 `-$1.32M` · SCHEDULE 13G/A (2026-08-28) · SI `2.3%` · DTC `2.3d` · Streak `1` | GEX omitted (OI `0`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`WSO`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/WSO.html) | `26.9%` *(5Y)* | `4.9%` | `0.0Y` | `+1.44%` | T1 $277.89 · T2 $267.43 · T3 $256.97 | $197.28M (`$3.95M`) | Jan 19 (`4.78%`) | Form4 `-$2.97M` · SCHEDULE 13G/A (2026-05-14) · SI `NR` | GEX omitted (OI `438`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`FIX`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/FIX.html) | `19.2%` *(5Y)* | `1.2%` | Net Cash | `+1.25%` | T1 $1,203.30 · T2 $1,153.42 · T3 $1,103.54 | $575.64M (`$11.51M`) | Feb 12 (`0.34%`) | Form4 `-$43K` · SCHEDULE 13G/A (2026-05-06) · SI `3.9%` · DTC `1.8d` *(2-pt NYSE)* | GEX omitted (OI `3,468`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`CMI`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/CMI.html) | `19.2%` *(5Y)* | `NR` *(5Y med)* | `1.3Y` | `+1.04%` | T1 $454.66 · T2 $442.50 · T3 $430.34 | $663.82M (`$13.28M`) | Feb 22 (`1.98%`) | Form4 `-$27.65M` (`1P`) · SCHEDULE 13G (2026-11-10) · SI `2.9%` · DTC `2.1d` *(2-pt NYSE)* | GEX omitted (OI `2,649`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`ON`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/ON.html) | `17.8%` *(5Y)* | `8.4%` | `0.2Y` | `+0.95%` | T1 $69.70 · T2 $66.05 · T3 $62.40 | $627.43M (`$12.55M`) | `NR` | Form4 `-$19.28M` · SCHEDULE 13G/A (2026-10-07) · SI `7.5%` · DTC `2.9d` · Streak `2` | Put `$65.00` / Call `$75.00` (OI `55,533`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`VRT`** (Lane B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/VRT.html) | `17.3%` *(5Y)* | `1.6%` | Net Cash | `-0.16%` | T1 $186.69 · T2 $175.34 · T3 $163.99 | $1.12B (`$22.49M`) | Feb 24 (`0.22%`) | Form4 `-$130.29M` · SCHEDULE 13G/A (2026-10-27) · SI `3.7%` · DTC `1.9d` *(2-pt NYSE)* | Put `$180.00` / Call `$230.00` (OI `104,020`) · V2.1 DERA bulk 13F NEW/EXITS queued |
| **`RAVE`** (Lane A · 3B) · [SSR](https://bobmahalo.github.io/Single-Stock-Scan/RAVE.html) | `50.0%` *(5Y)* | `7.2%` | Net Cash | `+6.31%` | T1 $2.43 · T2 $2.31 · T3 $2.19 | $120K (`$2K`) | `NR` | Form4 `NR` · SCHEDULE 13D/A (2026-05-15) · SI `0.5%` · DTC `2.3d` · Streak `4` | GEX omitted (OI `451`) · V2.1 DERA bulk 13F NEW/EXITS queued |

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

> **🛡️ Integrity Stamp:** `6` Feeds Verified · **`175` Auto-Quarantined** · **`2` Miracle Checks** · Generated `2026-12-24 04:46 HST · 09:46 EST · 14:46 UTC`

<details markdown="1">
<summary>🔬 <b>Open Full Data Integrity, Auto-Quarantine (175), Miracle Audit (2) & Source Provenance Log (Click to Expand)</b></summary>

### 🚫 `VER-1` Split & Market-Cap Auto-Quarantines (`25` largest of `153` shown)

| Ticker | Company | Gate / Rule | Exact Exclusion Reason |
| :--- | :--- | :--- | :--- |
| **`WMB`** | WILLIAMS COMPANIES, INC. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 2.08x (51.8% > 15% tolerance; SEC $90.31B vs. Nasdaq $187.51B; probable post-filing forward split / share lag) |
| **`SNDK`** | Sandisk Corp | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 9.00x (88.9% > 15% tolerance; SEC $12.42B vs. Nasdaq $111.82B; probable post-filing forward split / share lag) |
| **`CVNA`** | CARVANA CO. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.49x (32.9% > 15% tolerance; SEC $60.30B vs. Nasdaq $89.90B; probable post-filing forward split / share lag) |
| **`KMB`** | KIMBERLY CLARK CORP | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.85x (45.8% > 15% tolerance; SEC $33.77B vs. Nasdaq $62.30B; probable post-filing forward split / share lag) |
| **`ONC`** | BeOne Medicines Ltd. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 13.00x (1200.0% > 15% tolerance; SEC $668.43B vs. Nasdaq $51.42B; probable reverse split / share overhang) |
| **`SYY`** | SYSCO CORP | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.19x (15.7% > 15% tolerance; SEC $38.54B vs. Nasdaq $45.70B; probable post-filing forward split / share lag) |
| **`SKYD`** | Skydance Corp | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 4.48x (77.7% > 15% tolerance; SEC $9.54B vs. Nasdaq $42.78B; probable post-filing forward split / share lag) |
| **`TKO`** | TKO Group Holdings, Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 2.54x (60.7% > 15% tolerance; SEC $16.60B vs. Nasdaq $42.22B; probable post-filing forward split / share lag) |
| **`FOXA`** | Fox Corp | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.32x (24.4% > 15% tolerance; SEC $31.15B vs. Nasdaq $41.22B; probable post-filing forward split / share lag) |
| **`SYM`** | Symbotic Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 5.05x (80.2% > 15% tolerance; SEC $4.43B vs. Nasdaq $22.36B; probable post-filing forward split / share lag) |
| **`QNT`** | Quantinuum Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 7.22x (86.2% > 15% tolerance; SEC $2.30B vs. Nasdaq $16.64B; probable post-filing forward split / share lag) |
| **`SITM`** | SITIME Corp | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 3.00x (66.7% > 15% tolerance; SEC $4.88B vs. Nasdaq $14.64B; probable post-filing forward split / share lag) |
| **`VNOM`** | Viper Energy, Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.86x (46.2% > 15% tolerance; SEC $7.59B vs. Nasdaq $14.11B; probable post-filing forward split / share lag) |
| **`RIG`** | Transocean Ltd. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.95x (48.6% > 15% tolerance; SEC $5.35B vs. Nasdaq $10.42B; probable post-filing forward split / share lag) |
| **`KNTK`** | Kinetik Holdings Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 2.00x (50.1% > 15% tolerance; SEC $4.75B vs. Nasdaq $9.52B; probable post-filing forward split / share lag) |
| **`SUPN`** | Supernus, Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.76x (43.2% > 15% tolerance; SEC $3.96B vs. Nasdaq $6.98B; probable post-filing forward split / share lag) |
| **`CWEN`** | Clearway Energy, Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 5.86x (82.9% > 15% tolerance; SEC $1.13B vs. Nasdaq $6.63B; probable post-filing forward split / share lag) |
| **`MWH`** | SOLV Energy, Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.53x (34.8% > 15% tolerance; SEC $3.87B vs. Nasdaq $5.94B; probable post-filing forward split / share lag) |
| **`BROS`** | Dutch Bros Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.26x (20.9% > 15% tolerance; SEC $4.51B vs. Nasdaq $5.70B; probable post-filing forward split / share lag) |
| **`ANDG`** | Andersen Group Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 7.03x (85.8% > 15% tolerance; SEC $0.77B vs. Nasdaq $5.39B; probable post-filing forward split / share lag) |
| **`RRR`** | Red Rock Resorts, Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.82x (45.0% > 15% tolerance; SEC $2.76B vs. Nasdaq $5.02B; probable post-filing forward split / share lag) |
| **`EE`** | Excelerate Energy, Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 3.50x (71.4% > 15% tolerance; SEC $1.34B vs. Nasdaq $4.70B; probable post-filing forward split / share lag) |
| **`LGN`** | Legence Corp. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 1.39x (28.3% > 15% tolerance; SEC $3.18B vs. Nasdaq $4.44B; probable post-filing forward split / share lag) |
| **`WBI`** | WaterBridge Infrastructure LLC | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 2.23x (55.1% > 15% tolerance; SEC $1.82B vs. Nasdaq $4.05B; probable post-filing forward split / share lag) |
| **`MBLY`** | Mobileye Global Inc. | VER-1 (Split / MCap Quarantine) | VER-1 MCap divergence 3.37x (70.3% > 15% tolerance; SEC $1.19B vs. Nasdaq $4.01B; probable post-filing forward split / share lag) |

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
| **Nasdaq Public Equity Screener** | `https://api.nasdaq.com/api/screener/stocks` | `2026-12-24T14:46:45` | Verified (7,045 quotes; 4,036 1D flow) |
| **FRED Macro & Nominal GDP** | `https://fred.stlouisfed.org/graph/fredgraph.csv` | `2026-12-24` | Verified |
| **U.S. Treasury Daily Curve & FINRA Margin** | `https://home.treasury.gov · https://www.finra.org` | `2026-12-23` | Verified |
| **Schwab Market Data & OPRA Chains** | `https://api.schwabapi.com/marketdata/v1` | `2026-12-24 14:46 UTC` | Live (23 listed / 25 queried + SPY) |
| **FINRA / Nasdaq Bi-Monthly Short Interest & Earnings** | `https://api.nasdaq.com/api/quote/{symbol}/short-interest` | `2026-12-24 14:46 UTC` | Verified (24 SI · 25 earnings) |

</details>
