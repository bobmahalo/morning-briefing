# 📘 The Antigravity Tactical Dip & Pullback Radar: Master Architecture & Regime Curriculum
**Document:** Institutional Operating Manual & Dry-Powder Deployment Companion  
**System:** Antigravity V3 Core — Read-Only Macro Pullback & Liquidity Firewall Overlay  
**Primary Modules:** `ingestion/tactical_dip_data.py` | `models/tactical_dip_model.py` | `strategies/tactical_dip_engine.py` | `reporting/tactical_dip_report.py`  
**Methodology:** Strict Read-Only Liquidity Firewall | Confirmation-Heavy Scaling | Credit-First Vetoes | Zero Synthetic Fallbacks  

[☕ Daily Morning Briefing](https://bobmahalo.github.io/morning-briefing/) | [⚡ TL;DR](https://bobmahalo.github.io/morning-briefing/TLDR.html) | [📈 $100K Model Portfolio](https://bobmahalo.github.io/morning-briefing/PORTFOLIO.html) | [🎯 Tactical Dip Radar](https://bobmahalo.github.io/morning-briefing/TACTICAL_DIP.html) | [🗂️ Single Stock Directory](https://bobmahalo.github.io/Single-Stock-Scan/)  
[🎓 Master Curriculum](https://bobmahalo.github.io/morning-briefing/CURRICULUM.html) | [🔬 SSR Executive Curriculum](https://bobmahalo.github.io/morning-briefing/SSR_CURRICULUM.html) | [📘 Tactical Dip Curriculum](https://bobmahalo.github.io/morning-briefing/TACTICAL_CURRICULUM.html) | [🗄️ Open SEC Data Lake](https://bobmahalo.github.io/morning-briefing/DATA_LAKE.html)

> **🏛️ True Stock Ownership & Custody Education:** Holding shares in broker "Street Name" means you only hold a beneficial entitlement while Cede & Co. holds legal title. Learn how Direct Registration (DRS) protects your shares from broker insolvency and short-lending at **[WhyDRS.org](https://www.whydrs.org)** ([Advocacy](https://www.whydrs.org/advocacy) | [Free Resources](https://www.whydrs.org/free-resources)).

> **Disclaimer:** *This curriculum is for educational and quantitative research purposes only and does not constitute financial advice. The author is not a licensed financial advisor. All investments carry risk, and you should conduct your own due diligence before making any financial decisions.*

---

## 🏛️ Executive Philosophy: Solving Dry-Powder Paralysis Without Contaminating Single-Stock Alpha

When disciplined deep-value screens find only a handful of operating businesses trading at wide margins of safety, a systematic portfolio naturally accumulates substantial Treasury money-market dry powder. During broad market air-pockets, volatility spikes, or sovereign-debt scares, two opposite behavioral errors tend to dominate:

1. **Premature Heroism (Catching Wave 1):** Deploying excess cash on the first sharp red candle or initial `VIX` spike, only to absorb a deeper Wave 2 liquidation once credit spreads widen or dealer option hedges unpin.
2. **Perpetual Paralysis (Missing Structural Reclaims):** Keeping `100%` of unencumbered excess liquidity idle through the entire repair cycle because no deterministic pre-committed rules exist for broad index (`SPY`) or monetary metal (`GLDM` / `GLD`) pullbacks.

The **Antigravity Tactical Dip & Pullback Radar** addresses both failure modes as a **strictly read-only overlay** (`mode=ro` against `portfolio_tracker.sqlite`). It enforces two structural boundaries:

- **Zero Accounting Contamination:** Engine 1 (`Yield Stacker` CSPs) and Engine 3 (`$100K` Deep-Value Single-Stock Ledger) remain untouched. Single-stock telemetry, sleeve caps, and pending `T2`/`T3` limit orders are protected first before a single dollar is budgeted to tactical sleeves.
- **Probabilistic Restraint (`Practitioner_Front_Man` Leads, `Formal_Backstop` Vetoes):** Every deployment directive (`READY`, `LOCKED`, `VETOED`, `TRIM_ALERT`) is anchored to observable volatility term structure, corporate credit spreads, weekly institutional moving averages, and session liquidity — expressed in base-rate probabilities rather than bottom-calling certainty.

```text
                    TACTICAL DIP & PULLBACK RADAR TOPOLOGY
┌────────────────────────────────────────────────────────────────────────────┐
│ LAYER 1: READ-ONLY INGESTION (ingestion/tactical_dip_data.py)              │
│ • portfolio_tracker.sqlite (SQLite URI mode=ro — zero write permission)    │
│ • Multi-Source Price Consensus Router (ingestion/market_price_router.py):  │
│   Schwab primary + batched Yahoo + on-demand Stooq tie-break across 10     │
│   macro/ETF series anchored to last completed official NYSE close (16:00   │
│   ET / 13:00 ET half-day + 15m buffer; fail-closed PRICE_CONFLICT)         │
│ • Macro Vitals (HY OAS, CCC OAS, 10Y TIPS Real Yield, Fed Dir, FINRA Debt) │
└─────────────────────────────────────┬──────────────────────────────────────┘
                                      │
                                      ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ LAYER 2: PURE QUANT MODELS (models/tactical_dip_model.py)                  │
│ • Unencumbered Cash Waterfall (Cash - Tobin Floor - Pending Engine 3 Buys) │
│ • Daily/Weekly Technicals (200D SMA, 100W SMA, 200W SMA, Fast 200D Break)  │
│ • Vol/Credit/OpEx Calendar (VIX/VIX3M, HY OAS, Passive BAA10Y, Dec→Jan)    │
│ • Gold Microstructure (100W SMA + Pure 2-Leg HYP-16 2013 Trap Check)       │
└─────────────────────────────────────┬──────────────────────────────────────┘
                                      │
                                      ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ LAYER 3: DETERMINISTIC STATE MACHINE (strategies/tactical_dip_engine.py)   │
│ • Formal Backstop Vetoes: Missing Data, Holiday/Thin Book, HY >= 400 bps,  │
│   VIX/VIX3M >= 1.05 Backwardation                                          │
│ • Sleeve 1: SPY Patient Confirmation-Heavy (20% T1 / 50% T2 / 30% T3)      │
│ • Sleeve 2: Gold Clean 2-State Trend (25% Scout / 75% Full Scale, HYP-16)  │
│ • Sleeve 3: Volatility, Credit & Cross-Index Regime Monitor (Indicator)    │
└─────────────────────────────────────┬──────────────────────────────────────┘
                                      │
                                      ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ LAYER 4: ATOMIC REPORTING & WEB SYNC (reporting/tactical_dip_report.py)    │
│ • Auto-refreshed & dual-published by Option 2 (reconcile_portfolio.py)     │
│ • Embedded Dry-Powder Waterfall Bridge in PORTFOLIO.html                   │
│ • Full standalone dashboard at TACTICAL_DIP.html (fault-isolated)          │
└────────────────────────────────────────────────────────────────────────────┘
```

---

# MODULE 1: The Unencumbered Liquidity Firewall & `50 / 35 / 15` Capital Stack

## 1. Preventing Double-Counting of Dry Powder

A common portfolio-accounting error is treating raw brokerage cash as freely deployable when open Good-Til-Canceled (`GTC`) limit orders already have a claim on that liquidity. If Engine 3 holds pending `T2` retest and `T3` flush limit orders on single-stock positions, spending that cash on an index pullback risks starving the core single-stock ladders precisely when volatility triggers their fills.

The radar therefore computes **Truly Unencumbered Cash** via a strict read-only waterfall:

$$\text{Hard Floor} = \max\!\left(\$10{,}000.00,\; 0.10 \times \text{Total NAV}\right)$$

$$\text{Pending Engine 3 Encumbrance} = \sum_{i \in \text{PENDING BUY}} \left(\text{Target Price}_i \times \text{Target Shares}_i\right)$$

$$\text{Unencumbered Cash} = \max\!\left(0,\; \text{Live Cash Balance} - \text{Hard Floor} - \text{Pending Engine 3 Encumbrance}\right)$$

Only `PENDING` orders on the `BUY` side encumber cash (`FILLED` orders are already deducted from cash, and `PENDING SELL` targets generate liquidity rather than consuming it).

## 2. The Toe-Dip Capital Split (`50% / 35% / 15%`)

Once truly unencumbered cash is isolated, it is partitioned into three non-overlapping pools:

| Pool | Share of Unencumbered Cash | Deployment Structure | Economic Purpose |
| :--- | :---: | :--- | :--- |
| **Shopping-Spree Dry Powder Reserve** | **`50.0%`** | Held strictly liquid in Treasury / MMF sweep | Optionality reserve for severe single-stock dislocations or systemic washouts (`^VIX >= 40` / `HY OAS > 500 bps`) |
| **Sleeve 1: Broad Index (`SPY`)** | **`35.0%`** | `20%` `T1` Scout / `50%` `T2` Core Confirmation / `30%` `T3` Reserve | Captures broad equity drawdowns while weighting core capital toward confirmed trend repair |
| **Sleeve 2: Hard Assets (`GLDM` / `GLD`)** | **`15.0%`** | `25%` Scout Cap below `100W SMA` / `75%` Full Scale on weekly close `> 100W SMA` (paused on pure 2-leg `HYP-16` `2013` Trap) | Monetary/sovereign-collateral sleeve using clean 2-state trend + `2013` rotation shield |

Keeping `50%` of even the *unencumbered* excess pool untouched ensures that an investor maintains meaningful buying power if an orderly `-7%` pullback evolves into a deeper credit-cycle liquidation.

---

# MODULE 2: Sleeve 1 — Broad Index (`SPY`) Patient Confirmation-Heavy (`20% / 50% / 30%`)

## 1. Verified 20-Year Base Rates Behind Confirmation-Heavy Scaling (`2006–2026`)

Buying aggressively on the first day volatility spikes has a historically skewed risk profile, and standalone volatility filters carry their own regime blind spot:

- **Fresh `^VIX > 35` First-Spike vs. De-Escalation (`2006–2026`, `n = 11` Independent Episodes):** Waiting for volatility de-escalation (`^VIX < 30` and at least `-40%` off its trailing 60-day peak) avoided the major follow-on crash legs (`2008`: `-3.5%` vs. `-41.6%` subsequent 1Y drawdown; `2020`: `-3.7%` vs. `-25.1%`) and lifted 1-year win rate from `80%` to `90%` at a `+3.3%` median entry price gap. **Critical `2022` slow-grind caveat:** `^VIX >= 35` does not catch low-volatility grinding bear markets — after March `2022` de-escalation, `SPY` fell another `-20.9%` while `^VIX` lingered in `20–30` (causing standalone `HYP-17` to be retired in our Shadow Lab). That blind spot is precisely why `T1` stays capped at `20%` while the bulk `50%` `T2` waits for a full-liquidity weekly close above the `200D SMA` alongside credit checks.
- **Fast `> 5.5%` Breaks Below the `200D SMA` (`<= 5` Trading Sessions — Passive Context Only):** In our verified 20-year `SPY` audit (`2006–2026`), only **`n = 2`** full-sample episodes occurred (`2011`: `60` trading days to reclaim; `2026-11-20`: reclaimed in `8` trading days). Because sample size is tiny and it missed `2008`, `2020`, and `2022`, it was retired as a standalone timing switch (`HYP-32`) and is displayed strictly as a passive context note (`fast_200d_break_flagged`).
- **Confirmation Drag vs. Wave 2 Survival:** Requiring a full-liquidity weekly close back above the `200D SMA` for the bulk `50%` core tranche introduces modest entry lag on sharp V-bottoms in exchange for filtering out counter-trend bear-market rallies that fail at moving-average resistance.

## 2. Tranche Unlock Rules (`T1 / T2 / T3`)

| Tranche | Weight | Reference Price | Unlock Conditions (`READY`) | Active Vetoes (`VETOED`) |
| :--- | :---: | :---: | :--- | :--- |
| **`T1` Scout** | **`20%`** | Spot `SPY` | Full-liquidity session **AND** (`^VIX` de-escalation confirmed: 60D peak `>= 35`, spot `< 30`, `>= 40%` off peak **OR** Friday weekly close defending `>= 100W SMA` within `+3.0%`) | Missing core data, holiday half-day / `< 0.60x` vol, `HY OAS >= 400 bps`, or `VIX/VIX3M >= 1.05` |
| **`T2` Core Confirmation** | **`50%`** | `200D SMA` | Full-liquidity **Friday weekly close** strictly above `SPY` `200D SMA` (`weekly_close > sma_200d`) | Missing core/SMA data, holiday half-day / `< 0.60x` vol, or `HY OAS >= 400 bps` |
| **`T3` Wave-2 / Backtest** | **`30%`** | `100W SMA` (below `200D`) or `200D SMA` (reclaimed) | **Either** Wave-2 capitulation flush (`^VIX >= 35` with `SPY <= 1.01 × 100W SMA`) **OR** post-reclaim backtest holding `+0%` to `+2.0%` above `200D SMA` (with benign credit & full liquidity) | Missing core data (Note: Wave-2 flush is intentionally allowed to surface during high vol near `100W SMA` as a capitulation watch) |

## 3. Structural `T1` Invalidation (Avoiding Daily Whipsaws)

Broad index ETFs exhibit substantial intraday noise during elevated-volatility regimes, making tight daily stop-losses structurally prone to whipsaw exits. Accordingly, the `20%` `T1` scout carries **no tight daily stop**. Structural invalidation triggers **only** when both trend and credit confirm systemic deterioration simultaneously:

$$\text{T1 Invalidation} \iff \left(\text{SPY Weekly Close} < \text{100W SMA}\right) \;\land\; \left(\text{US HY OAS} > 450\text{ bps}\right)$$

Once `SPY` reclaims its `200D SMA` on a weekly basis, the sleeve transitions to a long-horizon core hold posture.

---

# MODULE 3: Sleeve 2 — Hard Assets & Gold (`GLDM` / `GLD`) Clean 2-State Trend + Pure 2-Leg `HYP-16` (`25% / 75%`)

## 1. The `100`-Week SMA Institutional Cost Basis & Clean 2-State Unlock

Gold frequently experiences multi-month or multi-year digestion cycles after strong parabolic advances. The **`100`-week simple moving average** (~2 years of completed weekly closes) approximates the rolling medium-term institutional cost basis:

- **Step 1 Scout (`25%` Cap below `100W SMA`):** Permits a disciplined starter allocation beneath the `100W SMA` **only when `Gold/SPY` holds at or above its `100W` average** (i.e., the pure 2-leg `2013` Secular Trap is inactive), netting out any locally supplied existing scout value (`--gold-held-usd` in local Option `8` runs; strictly `$0.00` on public `$100K` web publishes).
- **Step 2 Full Scale (`75%` Remainder):** Unlocks (`READY`) purely on a **completed weekly close strictly above the `100W SMA`** (`GLD` primary, `GC=F` fallback) with the `2013` Trap inactive — zero falsified `DXY` or miner-ratio hard locks blocking participation.

## 2. Why Legacy `DXY < 200W`, `GDX/GLD > 0.216`, and Hardcoded Chart Floors Were Retired

In our isolated Shadow Workbench V4 (`2006–2026` causal `T+1_OPEN` testing, live promotion ledger tracked in `shadow/reports/Shadow_Hypothesis_Blueprint.md`), our empirical audits exposed two broken locks in the original `2-of-3` Gold confirmation gate:

| Retired Gate / Context Gauge | 20-Year Empirical Finding | Current Role in Radar |
| :--- | :--- | :--- |
| **`DXY < 200W SMA` (`HYP-35`, Retired)** | Returned **`+108.7%` vs. `+511.9%` `GLD`** (`5.88%/yr` CAGR drag, almost zero drawdown cut: `-44.2%` vs. `-45.3%`, `p = 0.775`). Gold actually compounded faster during Strong-USD weeks (`+10.26%/yr` over `621` wks) than Weak-USD weeks (`+6.41%/yr` over `418` wks), rallying alongside a strong dollar in `28.5%` of 13W windows (e.g., `2022–2026`: `DXY +8.4%`, `GLD +96.9%`). | **Passive USD Context Only** (neutral `Strong-USD` / `Weak-USD` label; never locks Gold out) |
| **`GDX / GLD > 0.216` & Rolling Miner Ratios (`HYP-04` / `HYP-06`, Retired)** | Static `0.216` returned `-27.8%` vs. `+113.6%` `GDX` (`p = 0.806`) and rolling `200D` returned `+6.6%` (`p = 0.699`). Mining equities carry stock-market beta, cost inflation, and share dilution drag. | **Passive Cross-Asset Context Only** (`GDX/GLD` vs. `200D` avg & `GDX/SPY` 20D return; never locks Gold out) |
| **`10Y TIPS Real Yield` (`DFII10`)** | Useful valuation/opportunity-cost context alongside sovereign bullion flows, though sovereign buyers can still bid Gold during high real rates (`2024–2026`). | **Passive Discount-Rate Context Only** (spot level, `200D` SMA, and 30D delta) |
| **Hardcoded Chart Floors (Excised)** | Static calendar-vintage price constants (e.g., `$3,500` `GC=F` / `$322` `GLD`) decay across multi-year monetary regimes and violate formula-first design. | **Excised completely** from Layer 2 / Layer 3 logic |

## 3. Pure 2-Leg `HYP-16` (`2013` Secular Rotation Trap — `TRIM_ALERT`)

In `2013`, after gold broke below its `100W SMA`, bullion staged a `+20.7%` counter-trend rally while equities outperformed — trapping investors who averaged down during a multi-year rotation out of zero-coupon metal.

The engine enforces the exact **pure 2-leg `HYP-16` condition** on completed weekly closes, shifting both Gold steps to **`🚨 TRIM ALERT`**:

$$\text{2013 Secular Trap Active} \iff \left(\text{Gold Weekly Close} \le \text{100W SMA}\right) \;\land\; \left(\frac{\text{GLD}}{\text{SPY}} \text{ Weekly Close} < \text{100W MA}\right)$$

- **Empirical Profile & Honesty Caveat:** Over `19.5` years OOS, `HYP-16` delivered **`+607.1%` vs. `+511.9%` `GLD`** (`+543.3%` vs. `+113.5%` `HYP-35` on the common `2007+` window), reduced max drawdown from `-45.3%` to `-30.3%`, and passed `4/4` macro regimes (dodging the `2011–2015` bear: `+13.5%` vs. `-25.6%`). Because its conservative permutation `p = 0.33` / global BH-FDR `q = 0.68` does not clear statistical promotion (remaining unpromoted in Shadow Lab), adopting `HYP-16` is framed strictly as **harm-reduction simplification** replacing a falsified `5.88%/yr`-drag lock — not as proven alpha.

## 4. Vehicle Selection & IRS Collectibles Tax Friction (`GLDM` vs. `GLD`)

Physical-bullion grantor trusts (`GLD`, `GLDM`) have two practical frictions that matter over multi-year holding horizons:

- **Expense-Ratio Bullion Dilution:** Grantor trusts sell a fraction of their underlying gold bar inventory periodically to pay management fees. `GLDM` (`0.10%` annual ER) reduces annual fee drag by `75%` relative to `GLD` (`0.40%` annual ER), making `GLDM` the default buy-and-hold execution ticker while `GLD` / `GC=F` supply deeper multi-year price history for `100W` SMAs.
- **IRS `28%` Collectibles Tax Rate:** In standard U.S. taxable brokerage accounts, gains on physically backed gold grantor trusts held longer than one year are taxed by the IRS as **collectibles** (up to **`28%`** maximum federal long-term capital gains rate vs. `20%` for qualifying common equities). Holding physical gold ETFs inside tax-advantaged accounts (IRA / Roth IRA) eliminates that `800 bps` federal tax wedge.

---

# MODULE 4: Sleeve 3 — Volatility, Credit, Holiday Microstructure & OpEx Plumbing

Sleeve 3 operates strictly as an **indicator and veto layer at v1**. Standalone volatility ETPs (`UVXY`, `VXX`, `SVIX`) are intentionally excluded from execution due to futures-curve contango decay (on long-vol products) and acute left-tail gap risk (on short-vol products).

## 1. Priority-1 Formal Backstop Vetoes

| Plumbing Gauge | Threshold / Band | Operational Impact | Why It Matters |
| :--- | :---: | :--- | :--- |
| **`^VIX / ^VIX3M` Term Structure** | `>= 1.05` (`BACKWARDATION_PANIC`) | **VETOES `SPY` `T1`** | Short-dated 30D implied vol trading meaningfully above 3-month vol reflects acute demand for immediate crash protection; equities frequently remain unstable until the term structure flattens (`< 1.05`). |
| **US High-Yield OAS (`HY OAS`)** | `>= 400 bps` entry veto; `> 450 bps` `T1` invalidation; `>= 500 bps` washout watch | **VETOES `SPY` `T1` & `T2`** | Corporate credit sits senior to equity in the capital structure. Widening high-yield spreads (`>= 400 bps`) signal tightening refinancing conditions where equity dip-buying faces elevated default and earnings-revision risk. |
| **Holiday Half-Days & Thin Volume** | NYSE half-day (`Black Friday`, `Jul 3`, `Dec 24`) **OR** `SPY` vol `< 0.60x` 20D avg | **VETOES `SPY` `T1` & `T2`** | Options market makers strip non-trading calendar days out of short-dated option implied volatility ahead of holidays, creating a mechanical `VIX` compression artifact that often resets higher on Monday's full-liquidity open. Thin books also invalidate moving-average reclaim signals. |

## 2. Contextual Regime Modifiers (Read-Only Diagnostics)

- **Moody's Baa Corporate Spread (`FRED BAA10Y` vs. `200D` SMA — Passive Shadow `HYP-11` Context):** Displayed strictly read-only in Sleeve 3 alongside the live `HY OAS` veto. In our isolated Shadow Lab, weekly `BAA10Y < 200D SMA` was our leading duration-immune credit tail-insurance diagnostic (`-17.6%` vs. `-56.7%` `SPY` max drawdown, `0.70%/yr` drag, `p_cons = 0.065`), but remains strictly in forward observation (unpromoted in Shadow Lab) and **never vetoes `SPY` tranches**.
- **OpEx Calendar Window (`Dec OpEx → Jan` Unpinning):** Between mid-November and mid-January, the radar highlights the next `VIXOpEx` (Wednesday 30 days prior to the following month's 3rd Friday), Monthly OpEx (3rd Friday), and Quarterly OpEx. Large year-end institutional collar and short-put dealer inventories can mechanically cushion downside into December OpEx before expiring and unpinning price discovery in January.
- **FINRA Margin Leverage (`Rule 4521(d)`):** Ratios `>= 3.00x` free credit balances indicate elevated retail and institutional margin leverage — not a timing trigger by itself (due to the ~3-week reporting lag), but an amplifier that can accelerate forced liquidation cascades once trend breaks begin.
- **Cross-Index Dispersion (`QQQ` vs. `IWM`):** Compares 52-week drawdown and 20-day annualized realized volatility between mega-cap growth (`QQQ`) and domestic small caps (`IWM`) to distinguish narrow index-concentration air-pockets from broad domestic credit stress.

---

# MODULE 5: Operational Hygiene — Atomic Option `2` Dual-Publish & Public Privacy

To prevent **stale-page drift** (forgetting to run a rare-regime engine separately while `Morning_Briefing` and `PORTFOLIO.html` refresh daily), the Tactical Dip & Pullback Radar is wired directly into **Option `2`** (`scripts/reconcile_portfolio.py --reconcile --publish`):

1. **Exact Penny Synchronization:** Option `2` reconciles Engine 3 positions and updates `portfolio_tracker.sqlite` first, then immediately runs the read-only tactical snapshot against that freshly reconciled ledger so the cash balance, NAV, and pending `T2`/`T3` order encumbrances match `PORTFOLIO.html` and `TACTICAL_DIP.html` identically.
2. **Fault Isolation & Completed-Session Anchor (`23x5` Future-Proofing):** The tactical refresh runs inside an isolated wrapper (`refresh_tactical_dip_for_portfolio`). OHLCV bars route through the canonical multi-source consensus router (`ingestion/market_price_router.py`: Schwab primary + chunked Yahoo + on-demand Stooq tie-break) with `completed_only=True`, anchoring EOD volume, SMA, weekly-close, and consensus checks strictly to the last completed official NYSE composite session (`16:00 ET` regular / `13:00 ET` half-day + `15m` settlement buffer via `models/price_consensus.py::last_completed_nyse_session`). This ensures morning runs (e.g., `9:35 AM ET`) and `23x5` extended-hours sessions never inject partial-day `< 0.60x` volume artifacts, mid-week fake weekly closes, or live-vs-delayed `^VIX` consensus conflicts. If external feeds are unreachable, the radar falls back to verified local cache (`data_lake/tactical_dip_cache.json`, also trimmed to the last completed session) or fails closed (`PRICE_CONFLICT` / `DATA_UNAVAILABLE_VETO`, surfacing exact feed diagnostics) without ever blocking or corrupting Engine 3 portfolio reconciliation.
3. **Public vs. Local Privacy Boundary:** Any automated Option `2` publish or `--publish` run enforces `gold_held_usd = 0.0` so the public GitHub Pages site strictly reflects the paper `$100K` model portfolio. Ad-hoc local runs via **Option `8`** (`scripts/run_tactical_dip_radar.py --gold-held-usd <amt>`) remain available locally for personal sizing without touching public pages.

---

<details markdown="1">
<summary>📋 <b>Quick-Reference State Machine &amp; Fail-Closed Guardrails (Click to Expand)</b></summary>

| Overall Posture Badge | Triggering Condition | Operator Meaning |
| :--- | :--- | :--- |
| **`DATA_UNAVAILABLE_VETO`** | `SPY` or `^VIX` feed missing / empty | Fail-closed halt — never interpolate or fabricate prices; verify data feeds. |
| **`DEFENSIVE_VETO_ACTIVE`** | `T1` invalidation triggered, `HY OAS >= 400 bps`, or `VIX/VIX3M >= 1.05` | Credit or acute vol backwardation veto is active; preserve dry powder. |
| **`HOLIDAY_THIN_BOOK_WAIT`** | Scheduled NYSE half-day or `SPY` vol `< 0.60x` 20D avg | Liquidity/vol-decay artifact active; wait for full-volume session reset. |
| **`CONFIRMED_RECLAIM_DEPLOY`** | `SPY` `T2` Core Confirmation (`50%`) is `READY` | Full-liquidity Friday weekly close reclaimed `200D SMA` with benign credit. |
| **`SCOUT_TOE_DIP_READY`** | `SPY` `T1` Scout (`20%`) is `READY` (while `T2` remains `LOCKED`) | Full-liquidity vol de-escalation or `100W SMA` defense confirmed for starter scout. |
| **`PATIENT_DRY_POWDER_WATCH`** | No vetoes active, no `SPY` `T1`/`T2` triggers met | Normal patience posture; keep dry powder compounding in MMF sweep. |

</details>

---
*Manual maintained natively by Antigravity V3 Core — Synchronized with `models/tactical_dip_model.py`, `strategies/tactical_dip_engine.py`, and `reporting/tactical_dip_report.py`.*
