# 🗄️ Open SEC XBRL Data Lake & Wide-Net Market Scanner
**Generated:** 2026-12-26 15:53 UTC | **Coverage:** `5,311` Active `10-K`/`10-Q` SEC Filers (`3,885` Operating + `1,426` Fin/REIT · `68` Normalized Columns) | **Quotes:** `2026-12-26 15:17:31 UTC` (`Fresh`)

[☕ Daily Morning Briefing](https://bobmahalo.github.io/morning-briefing/) | [🗂️ Single Stock Directory](https://bobmahalo.github.io/Single-Stock-Scan/) | [🗄️ Open SEC Data Lake](https://bobmahalo.github.io/morning-briefing/DATA_LAKE.html)

> **🏛️ True Stock Ownership & Custody Education:** Holding shares in broker "Street Name" means you only hold a beneficial entitlement while Cede & Co. holds legal title. Learn how Direct Registration (DRS) protects your shares from broker insolvency and short-lending at **[WhyDRS.org](https://www.whydrs.org)** ([Advocacy](https://www.whydrs.org/advocacy) | [Free Resources](https://www.whydrs.org/free-resources)).

> **Disclaimer:** *This report and open dataset are for educational and informational purposes only and do not constitute financial advice. The author is not a licensed financial advisor. All investments carry risk, and you should conduct your own due diligence before making any financial decisions.*

## 1. Centralized SEC XBRL Data Lake (Direct Download & Query Endpoints)

Instead of burning paid API tokens querying slow-moving quarterly balance sheets one ticker at a time, this repository compiles the SEC EDGAR nightly bulk archives (`companyfacts.zip` + `submissions.zip`, `~2.8 GB` raw XBRL) through a deterministic CPA tag-fallback normalizer into a compact **`~2.6 MB`** dataset covering **`5,311` `10-K`/`10-Q` companies** across **`68` columns**. `SIC 6000–6799` Financials & REITs are retained in the master table (`Is_Financial_Or_REIT = True`) while excluded from operating Hunting Buckets and Stage 1 (alongside stale or deregistered/regime-shifted filers) and surfaced separately in `Financial_REIT_Signals.csv` (`258` pinned signals). Updated every weekend.

| Dataset Artifact | Scope & Row Count | Format | Direct Download / Query Link | Raw GitHub Endpoint (For Scripts & Bots) |
| :--- | :--- | :---: | :---: | :---: |
| **Master Universe (All Scanned Filers)** | `5,311` rows × `68` cols | `CSV` | [📥 Download CSV](https://bobmahalo.github.io/morning-briefing/data/Master_Universe_All_Stocks.csv) | [`raw/.../Master_Universe_All_Stocks.csv`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/Master_Universe_All_Stocks.csv) |
| **Master Universe SQLite Database** | `5,311` rows (`master_universe` table) | `SQLite3` | [📥 Download SQLite](https://bobmahalo.github.io/morning-briefing/data/master_universe.sqlite) | [`raw/.../master_universe.sqlite`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/master_universe.sqlite) |
| **Non-Dilutive Operating Hunting Buckets** | `699` fresh operating rows (`>= 1` bucket, non-Fin/REIT) | `CSV` | [📥 Download CSV](https://bobmahalo.github.io/morning-briefing/data/Hunting_Buckets_Sub5_and_DeepValue.csv) | [`raw/.../Hunting_Buckets_Sub5_and_DeepValue.csv`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/Hunting_Buckets_Sub5_and_DeepValue.csv) |
| **Stage 1 Forensic Convergence Shortlist** | `24` fresh operating multi-bucket survivors | `CSV` | [📥 Download CSV](https://bobmahalo.github.io/morning-briefing/data/Stage1_Convergence_Shortlist.csv) | [`raw/.../Stage1_Convergence_Shortlist.csv`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/Stage1_Convergence_Shortlist.csv) |
| **Financials & REITs Pinned Signals** | `258` fresh `SIC 6000–6799` buyback/insider signals | `CSV` | [📥 Download CSV](https://bobmahalo.github.io/morning-briefing/data/Financial_REIT_Signals.csv) | [`raw/.../Financial_REIT_Signals.csv`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/Financial_REIT_Signals.csv) |
| **CPA XBRL Tag Fallback Dictionary** | Ranked `us-gaap` aliases & derived identities | `YAML` | [📥 View YAML](https://bobmahalo.github.io/morning-briefing/data/xbrl_aliases.yaml) | [`raw/.../xbrl_aliases.yaml`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/xbrl_aliases.yaml) |

<details markdown="1">
<summary>⚡ <b>Quick-Start Code Snippets: Query All `5,311` Stocks in 1 Line (Python, SQLite, Google Sheets — Zero API Tokens)</b></summary>

### Option A: Python (`pandas`) — Zero Clone Required
```python
import pandas as pd

# Pull the entire normalized SEC operating universe directly over HTTPS:
url = "https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/Master_Universe_All_Stocks.csv"
df = pd.read_csv(url)

# Run your own custom screen (Columns 1-60 are pure un-opinionated fundamentals & forensics):
custom_screen = df[
    (df["ROIC_TTM_Pct"] >= 15.0)
    & (df["FCF_to_Price_Yield_Pct"] >= 8.0)
    & (df["Share_Count_1Y_Change_Pct"] <= 0.0)
    & (df["Piotroski_F_Score"] >= 7)
].sort_values("FCF_to_Price_Yield_Pct", ascending=False)
print(custom_screen[["Ticker", "Company_Name", "Share_Price", "FCF_to_Price_Yield_Pct", "ROIC_TTM_Pct"]].head(20))
```

### Option B: Google Sheets — Live Auto-Updating Sheet
Paste this into cell `A1` of any blank Google Sheet to import the Stage 1 Forensic Shortlist (or replace with `Master_Universe_All_Stocks.csv`):
```text
=IMPORTDATA("https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/Stage1_Convergence_Shortlist.csv")
```

### Option C: Local SQLite Query (`master_universe.sqlite`)
```sql
SELECT Ticker, Company_Name, Share_Price, Market_Cap_M, FCF_to_Price_Yield_Pct, Net_Cash_Ex_Debt_Per_Share, Piotroski_F_Score
FROM master_universe
WHERE Is_Dilution_Vampire = 0
  AND Net_Cash_to_Price_Yield_Pct >= 30.0
  AND Piotroski_F_Score >= 6
ORDER BY FCF_to_Price_Yield_Pct DESC;
```

</details>

<details markdown="1">
<summary>🤝 <b>Community Formula & CPA XBRL Tag Bounty ("Contribute Rules, Never Raw Data")</b></summary>

> **Why Contributors Submit Rules Instead of Mutated CSVs:**  
> Every weekend, the bulk scanner rebuilds all `5,311` rows from scratch out of the SEC EDGAR bulk archives. If a contributor manually edits a CSV, the next weekend refresh will overwrite it—and manual CSV edits cannot be audited for lookahead bias or unit errors.

| Contribution Type | Where It Lives in the Pipeline | How to Propose an Upgrade | Community Benefit |
| :--- | :--- | :--- | :--- |
| **1. Missing CPA XBRL Tag Fallback** | [`xbrl_aliases.yaml`](https://bobmahalo.github.io/morning-briefing/data/xbrl_aliases.yaml) | Identify a ticker where a standard GAAP line item shows `NR` due to an unusual CPA taxonomy tag and submit the `us-gaap:TagName` rank order. | Eliminates blank cells across all filers using that accounting convention. |
| **2. New Un-Opinionated Fundamental Column** | `models/wide_net_scoreboard.py` | Propose a deterministic accounting ratio or balance-sheet metric built from SEC `10-K`/`10-Q` line items (e.g., Interest Coverage, Cash Conversion Cycle, Gross Profitability). | Once verified by `pytest`, our weekend engine compiles and hosts your column across all `5,311` stocks automatically every week. |
| **3. Custom Strategy Sieve / Factor Idea** | Community Discussion / PR | Use Columns `1–60` (pure fundamentals & forensics) to test your own risk-tolerance rules, then share high-signal mathematical sieves for review. | Shared alpha discovery without duplicating `2.8 GB` SEC data pulls. |

</details>

---

## 2. Wide-Net Market Scanner: Universe Health & 4 Hunting Buckets

- **Total SEC `10-K`/`10-Q` Filers Scanned:** `5,311` (`3,885` Operating + `1,426` `SIC 6000–6799` Fin/REIT) — Operating breakdown: `3,415` non-dilutive + `470` quarantined by Step A Dilution Sieve (`496` total flagged across full lake)
- **Companies with Live Exchange Price:** `4,332` (`1,135` trading at `<= $5.00/sh`)
- **Stage 1 Multi-Bucket Forensic Survivors:** `24` companies passing all binary solvency, dilution, and F-Score gates

### Summary of the 4 Hunting Buckets

| Hunting Bucket | Total Qualifiers | Sub-$5.00 (`<= $5`) | `$5.01 - $20.00` | `> $20.00` |
| :--- | ---: | ---: | ---: | ---: |
| **1. Net Cash Floor / Graham NCAV (`Bucket_1_Net_Cash_Floor`)** | **151** | `86` | `52` | `13` |
| **2. High-FCF Deep Value Turnaround (`Bucket_2_High_FCF_Turnaround`)** | **115** | `26` | `42` | `47` |
| **3. Cannibal Share Buybacks (`Bucket_3_Cannibal_Buybacks`)** | **298** | `9` | `47` | `242` |
| **4. C-Suite / Cluster Insider Buying (`Bucket_4_Cluster_Insider_Buy`)** | **284** | `120` | `77` | `81` |
| **Supplemental: Deep Tangible Book Discount (`TBV >= 80%`, Ex-Bucket 1)** | **181** | `42` | `82` | `57` |

## Bucket 1: Net Cash Floor & Graham NCAV (`Bucket_1_Net_Cash_Floor`)

| Ticker | Company | Price | Market Cap ($M) | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | 1Y Shares % | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **WETH** | Wetouch Technology Inc. | `$0.85` | $37.87M | `$3.81` | `$3.97` | `$4.32` | **NR** | `272.29%` | `5/9` | `1_NET_CASH_FLOOR` |
| **ENSC** | Ensysce Biosciences, Inc. | `$0.38` | $7.37M | `$1.52` | `$1.39` | `$1.41` | **NR** | `449.43%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **PLRX** | PLIANT THERAPEUTICS, INC. | `$0.53` | $33.07M | `$1.83` | `$1.63` | `$2.04` | **-201.95%** | `0.88%` | `2/9` | `1_NET_CASH_FLOOR` |
| **KLRS** | Kalaris Therapeutics, Inc. | `$1.04` | $24.76M | `$3.42` | `$1.83` | `$1.99` | **NR** | `27.28%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **MSAI** | MultiSensor AI Holdings, Inc | `$2.83` | $6.28M | `$9.15` | `$10.17` | `$12.05` | **NR** | `155.76%` | `3/9` | `1_NET_CASH_FLOOR` |
| **CTNT** | CHEETAH NET SUPPLY CHAIN SER | `$1.56` | $4.17M | `$4.83` | `$32.40` | `$32.67` | **NR** | `66.91%` | `4/9` | `1_NET_CASH_FLOOR` |
| **AVZO** | Avenzo Therapeutics, Inc. | `$6.78` | $36.50M | `$16.85` | `$16.99` | `$17.14` | **NR** | `1.47%` | `4/9` | `1_NET_CASH_FLOOR` |
| **MRLN** | Merlin, Inc. | `$0.63` | $64.74M | `$1.54` | `$1.21` | `$-0.25` | **NR** | `45.22%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **PHUN** | Phunware, Inc. | `$1.84` | $38.04M | `$4.17` | `$3.94` | `$3.96` | **NR** | `2.42%` | `2/9` | `1_NET_CASH_FLOOR` |
| **XLO** | Xilio Therapeutics, Inc. | `$7.53` | $53.19M | `$16.45` | `$8.48` | `$9.66` | **-108.33%** | `-86.54%` | `5/9` | `1_NET_CASH_FLOOR` |
| **AIFA** | All In FutureTech Alliance,  | `$2.84` | $18.23M | `$6.15` | `$3.08` | `$4.26` | **NR** | `-1.52%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **PEW** | GrabAGun Digital Holdings In | `$1.39` | $41.13M | `$2.99` | `$2.84` | `$3.38` | **-44.48%** | `-1.41%` | `3/9` | `1_NET_CASH_FLOOR` |
| **BCYC** | BICYCLE THERAPEUTICS PLC | `$3.04` | $212.74M | `$6.52` | `$6.80` | `$7.22` | **-83.22%** | `0.98%` | `1/9` | `1_NET_CASH_FLOOR` |
| **IMA** | ImageneBio, Inc. | `$3.20` | $39.86M | `$6.71` | `$9.33` | `$10.29` | **NR** | `11.40%` | `3/9` | `1_NET_CASH_FLOOR` |
| **SGLY** | Singularity Future Technolog | `$4.24` | $23.74M | `$8.73` | `$8.02` | `$8.22` | **NR** | `-23.22%` | `1/9` | `1_NET_CASH_FLOOR` |
| **FBIO** | Fortress Biotech, Inc. | `$1.79` | $60.58M | `$3.58` | `$3.18` | `$4.74` | **NR** | `1.95%` | `4/9` | `1_NET_CASH_FLOOR · 4_CLUSTER_INSIDER_BUY` |
| **ZEO** | Zeo Energy Corp. | `$0.21` | $1.18M | `$0.41` | `$1.65` | `$-0.98` | **58.96%** | `NR` | `4/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND · 4_CLUSTER_INSIDER_BUY` |
| **INVE** | INVE Technologies, Inc. | `$2.16` | $51.54M | `$3.60` | `$3.38` | `$5.49` | **NR** | `0.44%` | `3/9` | `1_NET_CASH_FLOOR` |
| **EDSA** | Edesa Biotech, Inc. | `$2.37` | $19.75M | `$3.84` | `$3.56` | `$3.79` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR` |
| **RNA** | Atrium Therapeutics, Inc. | `$6.73` | $145.18M | `$10.73` | `$9.23` | `$9.50` | **-42.81%** | `-0.40%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **SCYX** | SCYNEXIS INC | `$2.90` | $28.86M | `$4.56` | `$4.16` | `$5.93` | **NR** | `89.87%` | `4/9` | `1_NET_CASH_FLOOR` |
| **JANX** | Janux Therapeutics, Inc. | `$9.98` | $610.61M | `$15.12` | `$14.50` | `$14.90` | **-8.87%** | `1.72%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **CLYD** | Clywedog Therapeutics Holdin | `$7.78` | $28.13M | `$10.86` | `$9.14` | `$10.62` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR` |
| **NNDM** | Nano Dimension Ltd. | `$1.12` | $222.02M | `$1.56` | `$1.98` | `$2.78` | **NR** | `-4.32%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **JAGU** | Jaguar Uranium Corp. | `$0.63` | $12.83M | `$0.88` | `$0.80` | `$1.20` | **NR** | `123.53%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **DUKR** | DUKE Robotics Corp. | `$1.39` | $4.76M | `$1.84` | `$1.68` | `$1.75` | **NR** | `56.08%` | `4/9` | `1_NET_CASH_FLOOR` |
| **NNE** | Nano Nuclear Energy Inc. | `$7.90` | $426.45M | `$10.38` | `$10.35` | `$11.00` | **NR** | `36.84%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **YARW** | Yarrow Bioscience, Inc. | `$13.78` | $209.94M | `$17.97` | `$17.55` | `$17.56` | **NR** | `-8.58%` | `1/9` | `1_NET_CASH_FLOOR` |
| **MED** | MEDIFAST INC | `$10.57` | $118.20M | `$13.58` | `$12.74` | `$16.12` | **-3.27%** | `1.74%` | `4/9` | `1_NET_CASH_FLOOR` |
| **CABR** | Caring Brands, Inc. | `$0.53` | $6.08M | `$0.66` | `$0.68` | `$0.46` | **NR** | `-16.26%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **FCEL** | FUELCELL ENERGY INC | `$6.11` | $489.29M | `$7.57` | `$6.38` | `$11.55` | **NR** | `67.89%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **MNOV** | MEDICINOVA INC | `$0.46` | $23.57M | `$0.56` | `$0.51` | `$0.61` | **-41.60%** | `4.46%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **EROC** | ERock, Inc. | `$8.77` | $422.49M | `$10.61` | `$2.11` | `NR` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR` |
| **MYPS** | PLAYSTUDIOS, Inc. | `$6.67` | $80.33M | `$7.59` | `$6.29` | `$8.07` | **25.24%** | `-4.18%` | `5/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **ALDX** | Aldeyra Therapeutics, Inc. | `$1.03` | $62.17M | `$1.15` | `$0.58` | `$0.58` | **NR** | `0.32%` | `NR/9` | `1_NET_CASH_FLOOR · 4_CLUSTER_INSIDER_BUY` |
| **NB** | NIOCORP DEVELOPMENTS LTD | `$2.47` | $361.79M | `$2.75` | `$2.59` | `$2.93` | **NR** | `99.89%` | `NR/9` | `1_NET_CASH_FLOOR` |
| [**KROS**](https://bobmahalo.github.io/Single-Stock-Scan/KROS.html) | Keros Therapeutics, Inc. | `$11.19` | $219.60M | `$12.45` | `$13.22` | `$14.22` | **-21.98%** | `-35.59%` | `6/9` | `1_NET_CASH_FLOOR` |
| **MBLY** | Mobileye Global Inc. | `$4.78` | $1,206.49M | `$5.09` | `$5.76` | `$9.19` | **26.27%** | `16.85%` | `5/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **ELOX** | Eloxx Pharmaceuticals, Inc. | `$13.20` | $53.94M | `$13.77` | `$10.05` | `$10.05` | **NR** | `1,787.34%` | `2/9` | `1_NET_CASH_FLOOR` |
| **LGL** | LGL GROUP INC | `$6.84` | $86.27M | `$6.89` | `$6.86` | `$6.81` | **NR** | `128.02%` | `4/9` | `1_NET_CASH_FLOOR` |

## Bucket 2: High-FCF Deep Value Turnarounds (`Bucket_2_High_FCF_Turnaround`)

| Ticker | Company | Price | Market Cap ($M) | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | 1Y Shares % | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| [**SNDK**](https://bobmahalo.github.io/Single-Stock-Scan/SNDK.html) | Sandisk Corp | `$87.46` | $12,444.63M | `$34.68` | `$54.07` | `$92.34` | **139.54%** | `-2.91%` | `7/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **FLUX** | Flux Power Holdings, Inc. | `$0.18` | $3.96M | `$-0.36` | `$-0.17` | `$-0.05` | **125.33%** | `2.92%` | `3/9` | `2_HIGH_FCF_TURNAROUND` |
| **MKTW** | MARKETWISE, INC. | `$19.26` | $56.53M | `$7.34` | `$-124.76` | `$-23.43` | **92.18%** | `12.97%` | `3/9` | `2_HIGH_FCF_TURNAROUND` |
| **LIVE** | LIVE VENTURES Inc | `$6.16` | $18.83M | `$-19.90` | `$-39.03` | `$7.22` | **90.10%** | `-0.48%` | `NR/9` | `2_HIGH_FCF_TURNAROUND` |
| [**DLTH**](https://bobmahalo.github.io/Single-Stock-Scan/DLTH.html) | DULUTH HOLDINGS INC. | `$2.72` | $96.20M | `$-1.72` | `$-1.15` | `$4.83` | **66.40%** | `2.46%` | `7/9` | `2_HIGH_FCF_TURNAROUND` |
| **EBS** | Emergent BioSolutions Inc. | `$5.61` | $288.44M | `$-6.57` | `$-2.41` | `$1.18` | **65.32%** | `-2.10%` | `7/9` | `2_HIGH_FCF_TURNAROUND` |
| [**CRMD**](https://bobmahalo.github.io/Single-Stock-Scan/CRMD.html) | CorMedix Inc. | `$5.96` | $474.04M | `$4.42` | `$0.59` | `$1.05` | **64.94%** | `0.95%` | `6/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND · 4_CLUSTER_INSIDER_BUY` |
| **PLTK** | Playtika Holding Corp. | `$1.94` | $742.39M | `$-5.03` | `$-7.61` | `$-6.27` | **64.83%** | `1.76%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| **ZEO** | Zeo Energy Corp. | `$0.21` | $1.18M | `$0.41` | `$1.65` | `$-0.98` | **58.96%** | `NR` | `4/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND · 4_CLUSTER_INSIDER_BUY` |
| [**CRWS**](https://bobmahalo.github.io/Single-Stock-Scan/CRWS.html) | CROWN CRAFTS INC | `$2.29` | $24.90M | `$-1.25` | `$2.00` | `$3.26` | **56.36%** | `1.58%` | `NR/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **IMMR** | IMMERSION CORP | `$9.38` | $312.58M | `$3.11` | `$6.97` | `$7.25` | **45.59%** | `0.67%` | `5/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| [**DXC**](https://bobmahalo.github.io/Single-Stock-Scan/DXC.html) | DXC Technology Co | `$14.84` | $2,307.18M | `$-13.47` | `$-25.16` | `$16.27` | **44.64%** | `-10.72%` | `6/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **KODK** | EASTMAN KODAK CO | `$11.16` | $1,088.10M | `$2.02` | `$-0.18` | `$6.41` | **42.74%** | `14.48%` | `6/9` | `2_HIGH_FCF_TURNAROUND` |
| **COLL** | COLLEGIUM PHARMACEUTICAL, IN | `$26.33` | $818.22M | `$-5.16` | `$-38.22` | `$-33.21` | **41.10%** | `-1.69%` | `5/9` | `2_HIGH_FCF_TURNAROUND` |
| **SENEA** | Seneca Foods Corp | `$35.76` | $244.49M | `$-4.54` | `$46.62` | `$117.32` | **37.28%** | `-1.61%` | `NR/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| [**UFI**](https://bobmahalo.github.io/Single-Stock-Scan/UFI.html) | UNIFI INC | `$5.26` | $97.78M | `$-3.81` | `$3.31` | `NR` | **35.75%** | `1.24%` | `6/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **PBF** | PBF Energy Inc. | `$60.92` | $7,478.32M | `$-1.12` | `$-8.95` | `$64.81` | **35.10%** | `4.07%` | `3/9` | `2_HIGH_FCF_TURNAROUND` |
| **DK** | Delek US Holdings, Inc. | `$56.60` | $3,430.76M | `$-34.91` | `$-54.27` | `NR` | **35.02%** | `0.94%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| **LCUT** | LIFETIME BRANDS, INC | `$6.39` | $146.87M | `$-8.33` | `$-1.23` | `$3.49` | **34.54%** | `1.45%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| **IMXI** | International Money Express, | `$4.88` | $147.47M | `$0.63` | `$0.45` | `$3.18` | **32.32%** | `1.69%` | `NR/9` | `2_HIGH_FCF_TURNAROUND` |
| **DSP** | Viant Technology Inc. | `$9.81` | $208.20M | `$7.64` | `$7.99` | `$3.88` | **32.31%** | `10.66%` | `7/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **PARR** | PAR PACIFIC HOLDINGS, INC. | `$64.68` | $3,238.98M | `$-2.51` | `$5.56` | `$43.80` | **31.70%** | `-0.43%` | `6/9` | `2_HIGH_FCF_TURNAROUND` |
| **SNWV** | SANUWAVE Health, Inc. | `$0.97` | $8.34M | `$0.47` | `$-1.21` | `$-0.83` | **31.17%** | `0.30%` | `6/9` | `2_HIGH_FCF_TURNAROUND` |
| **TBLA** | Taboola.com Ltd. | `$1.97` | $563.03M | `$-0.09` | `$-0.34` | `$1.31` | **31.07%** | `-6.50%` | `5/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| [**M**](https://bobmahalo.github.io/Single-Stock-Scan/M.html) | Macy's, Inc. | `$18.01` | $4,667.18M | `$-16.73` | `$-16.93` | `$13.76` | **30.17%** | `-2.53%` | `7/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **GDRX** | GoodRx Holdings, Inc. | `$2.15` | $752.62M | `$-0.46` | `$-0.10` | `$0.75` | **29.01%** | `0.65%` | `6/9` | `2_HIGH_FCF_TURNAROUND` |
| **HBB** | Hamilton Beach Brands Holdin | `$27.77` | $373.67M | `$2.04` | `$10.43` | `$15.88` | **28.69%** | `-0.38%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| [**NRDS**](https://bobmahalo.github.io/Single-Stock-Scan/NRDS.html) | NERDWALLET, INC. | `$7.95` | $514.37M | `$1.03` | `$2.01` | `$3.11` | **28.38%** | `-15.86%` | `8/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **JVA** | COFFEE HOLDING CO INC | `$4.99` | $28.49M | `$-0.21` | `$4.29` | `$5.43` | **28.01%** | `0.00%` | `2/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **VSNT** | Versant Media Group, Inc. | `$42.74` | $5,921.11M | `$-13.53` | `$-14.55` | `$-0.65` | **27.70%** | `-3.91%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| **MSGM** | Motorsport Games Inc. | `$3.56` | $19.07M | `$0.70` | `$0.47` | `$0.34` | **27.55%** | `-1.67%` | `5/9` | `2_HIGH_FCF_TURNAROUND` |
| **AMN** | AMN HEALTHCARE SERVICES INC | `$31.32` | $1,207.79M | `$-13.46` | `$-18.52` | `$-5.65` | **27.08%** | `0.39%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| **JILL** | J.Jill, Inc. | `$11.62` | $171.07M | `$-8.65` | `$-10.22` | `$2.21` | **27.02%** | `-2.60%` | `5/9` | `2_HIGH_FCF_TURNAROUND` |
| **HCAT** | Health Catalyst, Inc. | `$1.26` | $95.96M | `$0.83` | `$0.54` | `$1.11` | **26.79%** | `7.67%` | `4/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **ANDG** | Andersen Group Inc. | `$47.87` | $776.25M | `$-13.11` | `$-7.40` | `$-47.25` | **26.55%** | `NR` | `NR/9` | `2_HIGH_FCF_TURNAROUND` |
| **YELP** | YELP INC | `$18.24` | $993.95M | `$0.43` | `$-0.31` | `$4.26` | **26.46%** | `-11.38%` | `7/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **ADT** | ADT Inc. | `$10.00` | $7,305.31M | `$-10.47` | `$-15.53` | `$-8.38` | **26.38%** | `NR` | `7/9` | `2_HIGH_FCF_TURNAROUND` |
| **MBLY** | Mobileye Global Inc. | `$4.78` | $1,206.49M | `$5.09` | `$5.76` | `$9.19` | **26.27%** | `16.85%` | `5/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **MYPS** | PLAYSTUDIOS, Inc. | `$6.67` | $80.33M | `$7.59` | `$6.29` | `$8.07` | **25.24%** | `-4.18%` | `5/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **CRI** | CARTERS INC | `$34.70` | $1,273.23M | `$-19.84` | `$-5.42` | `$15.76` | **25.11%** | `0.67%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |

## Bucket 3: Cannibal Buybacks (`Bucket_3_Cannibal_Buybacks`)

| Ticker | Company | Price | Market Cap ($M) | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | 1Y Shares % | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **AMCX** | AMC Global Media Inc. | `$9.59` | $401.31M | `$-31.01` | `$-35.26` | `$12.86` | **23.94%** | `-25.64%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **BTMD** | biote Corp. | `$0.73` | $20.15M | `$-4.34` | `$-4.29` | `$-2.72` | **36.76%** | `-25.32%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **IBTA** | Ibotta, Inc. | `$56.54` | $1,320.15M | `$5.34` | `$5.21` | `$10.21` | **6.17%** | `-20.52%` | `4/9` | `3_CANNIBAL_BUYBACKS` |
| **FOUR** | Shift4 Payments, Inc. | `$43.00` | $3,222.59M | `$-57.35` | `$-67.53` | `$-17.16` | **19.36%** | `-20.08%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **PAYC** | Paycom Software, Inc. | `$245.56` | $11,058.74M | `$-13.98` | `$-21.99` | `$13.95` | **5.96%** | `-19.97%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **YEXT** | Yext, Inc. | `$6.97` | $689.88M | `$-1.36` | `$-2.52` | `$-0.76` | **7.68%** | `-19.68%` | `7/9` | `3_CANNIBAL_BUYBACKS` |
| **PRKS** | United Parks & Resorts Inc. | `$31.89` | $1,448.99M | `$-52.10` | `$-64.88` | `$-13.19` | **10.37%** | `-16.71%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **ZD** | ZIFF DAVIS, INC. | `$48.84` | $1,616.72M | `$15.54` | `$8.40` | `$18.25` | **6.71%** | `-16.21%` | `7/9` | `3_CANNIBAL_BUYBACKS` |
| **PINS** | PINTEREST, INC. | `$20.61` | $12,008.46M | `$-2.69` | `$1.18` | `$4.37` | **10.51%** | `-16.11%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| [**NRDS**](https://bobmahalo.github.io/Single-Stock-Scan/NRDS.html) | NERDWALLET, INC. | `$7.95` | $514.37M | `$1.03` | `$2.01` | `$3.11` | **28.38%** | `-15.86%` | `8/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **BFAM** | BRIGHT HORIZONS FAMILY SOLUT | `$47.36` | $2,270.01M | `$-41.52` | `$-50.00` | `$-22.54` | **11.16%** | `-15.25%` | `8/9` | `3_CANNIBAL_BUYBACKS` |
| **DBX** | DROPBOX, INC. | `$35.86` | $8,072.09M | `$-14.49` | `$-16.59` | `$-11.89` | **11.34%** | `-15.09%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **CRM** | Salesforce, Inc. | `$156.67` | $124,709.32M | `$-44.07` | `$-64.87` | `$-36.35` | **11.58%** | `-15.05%` | `7/9` | `3_CANNIBAL_BUYBACKS` |
| **PD** | PagerDuty, Inc. | `$16.74` | $1,306.63M | `$-2.26` | `$-1.33` | `$1.13` | **9.00%** | `-14.95%` | `7/9` | `3_CANNIBAL_BUYBACKS` |
| **DIN** | Dine Brands Global, Inc. | `$36.16` | $444.59M | `$-126.31` | `$-143.12` | `$-86.47` | **12.01%** | `-14.76%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **PGNY** | Progyny, Inc. | `$38.34` | $2,823.64M | `$1.24` | `$2.75` | `$5.35` | **6.36%** | `-14.57%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| [**HOG**](https://bobmahalo.github.io/Single-Stock-Scan/HOG.html) | HARLEY-DAVIDSON, INC. | `$29.24` | $2,953.02M | `$-3.41` | `$2.82` | `$29.39` | **10.56%** | `-14.52%` | `8/9` | `3_CANNIBAL_BUYBACKS · 4_CLUSTER_INSIDER_BUY` |
| **CHTR** | CHARTER COMMUNICATIONS, INC. | `$184.47` | $21,572.74M | `$-922.84` | `$-1,217.90` | `$-160.46` | **18.21%** | `-14.26%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **BILL** | BILL Holdings, Inc. | `$61.71` | $5,299.84M | `$-27.54` | `$6.49` | `$8.80` | **7.81%** | `-14.25%` | `4/9` | `3_CANNIBAL_BUYBACKS` |
| **MIDD** | MIDDLEBY Corp | `$131.70` | $5,736.26M | `$-40.28` | `$-33.88` | `$-18.52` | **6.49%** | `-13.53%` | `4/9` | `3_CANNIBAL_BUYBACKS` |
| **CPRI** | Capri Holdings Ltd | `$13.82` | $1,428.29M | `$-13.35` | `$-19.09` | `$-6.61` | **12.88%** | `-13.26%` | `8/9` | `3_CANNIBAL_BUYBACKS` |
| **IIIV** | i3 Verticals, Inc. | `$20.36` | $604.82M | `$-4.04` | `$-6.13` | `$-5.60` | **8.81%** | `-13.10%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **SMPL** | Simply Good Foods Co | `$13.47` | $1,170.03M | `$-2.50` | `$-1.74` | `$-0.61` | **13.41%** | `-13.01%` | `5/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **CARS** | Cars.com Inc. | `$17.01` | $885.81M | `$-7.58` | `$-6.77` | `$-4.06` | **17.00%** | `-12.94%` | `6/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **ETSY** | ETSY INC | `$74.37` | $6,411.13M | `$-11.15` | `$-14.41` | `$-8.30` | **9.24%** | `-12.66%` | `4/9` | `3_CANNIBAL_BUYBACKS` |
| **TENB** | Tenable Holdings, Inc. | `$56.62` | $5,917.22M | `$-10.76` | `$-9.45` | `$-7.84` | **4.74%** | `-12.43%` | `7/9` | `3_CANNIBAL_BUYBACKS` |
| **AN** | AUTONATION, INC. | `$179.11` | $5,728.57M | `$-30.15` | `$-268.86` | `$-12.65` | **0.40%** | `-12.31%` | `5/9` | `3_CANNIBAL_BUYBACKS · 4_CLUSTER_INSIDER_BUY` |
| **ZG** | ZILLOW GROUP, INC. | `$27.94` | $6,295.02M | `$0.54` | `$3.01` | `$5.11` | **4.97%** | `-12.07%` | `7/9` | `3_CANNIBAL_BUYBACKS` |
| **CROX** | Crocs, Inc. | `$144.53` | $6,608.64M | `$-32.80` | `$-41.73` | `$-8.13` | **11.41%** | `-11.92%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **FCN** | FTI CONSULTING, INC | `$207.39` | $5,652.25M | `$-36.68` | `$-21.74` | `$2.62` | **6.26%** | `-11.73%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **YELP** | YELP INC | `$18.24` | $993.95M | `$0.43` | `$-0.31` | `$4.26` | **26.46%** | `-11.38%` | `7/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **HGV** | Hilton Grand Vacations Inc. | `$38.14` | $2,891.88M | `NR` | `NR` | `$-8.97` | **16.36%** | `-11.36%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| [**PYPL**](https://bobmahalo.github.io/Single-Stock-Scan/PYPL.html) | PayPal Holdings, Inc. | `$57.17` | $47,488.73M | `$-4.77` | `$-1.91` | `$10.25` | **13.26%** | `-11.22%` | `8/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **UTMD** | UTAH MEDICAL PRODUCTS INC | `$70.59` | $201.15M | `$29.74` | `$33.48` | `$37.00` | **5.40%** | `-11.05%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **DVA** | DAVITA INC. | `$165.17` | $10,389.19M | `$-205.04` | `$-200.57` | `$-132.91` | **12.45%** | `-10.91%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| [**DXC**](https://bobmahalo.github.io/Single-Stock-Scan/DXC.html) | DXC Technology Co | `$14.84` | $2,307.18M | `$-13.47` | `$-25.16` | `$16.27` | **44.64%** | `-10.72%` | `6/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **GDDY** | GoDaddy Inc. | `$105.16` | $12,753.25M | `NR` | `NR` | `$-38.78` | **13.67%** | `-10.26%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **CVEO** | Civeo Corp | `$34.26` | $354.14M | `$-19.77` | `$-16.46` | `$6.95` | **8.34%** | `-10.23%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| [**ZUMZ**](https://bobmahalo.github.io/Single-Stock-Scan/ZUMZ.html) | Zumiez Inc | `$11.06` | $168.85M | `$-11.38` | `$-3.01` | `$15.87` | **12.57%** | `-9.93%` | `8/9` | `3_CANNIBAL_BUYBACKS` |
| **DHX** | DHI GROUP, INC. | `$4.27` | $181.37M | `$-0.83` | `$-1.66` | `$-1.08` | **12.27%** | `-9.93%` | `4/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |

## Bucket 4: Cluster & C-Suite Insider Buying (`Bucket_4_Cluster_Insider_Buy`)

| Ticker | Company | Price | Market Cap ($M) | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | 1Y Shares % | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **BRVE** | Braveheart Bio, Inc. | `$33.48` | $3,008.86M | `$1.34` | `$3.81` | `$5.54` | **NR** | `1,765.60%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| [**GME**](https://bobmahalo.github.io/Single-Stock-Scan/GME.html) | GameStop Corp. | `$22.22` | $11,218.55M | `$4.34` | `$4.13` | `$15.14` | **6.60%** | `12.70%` | `6/9` | `4_CLUSTER_INSIDER_BUY` |
| **DPC** | DPC Holdings PLC | `$36.35` | $5,430.44M | `$1.17` | `$1.93` | `$4.42` | **NR** | `32.56%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **SCTX** | Scribe Therapeutics, Inc. | `$12.86` | $243.54M | `$8.81` | `$6.13` | `$6.61` | **NR** | `496.86%` | `NR/9` | `1_NET_CASH_FLOOR · 4_CLUSTER_INSIDER_BUY` |
| **LILA** | Liberty Latin America Ltd. | `$10.66` | $2,075.50M | `$-43.57` | `$-46.82` | `$-13.43` | **NR** | `-6.26%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **COHR** | COHERENT CORP. | `$257.40` | $50,697.16M | `$-13.17` | `$-3.36` | `$34.94` | **-3.62%** | `25.33%` | `6/9` | `4_CLUSTER_INSIDER_BUY` |
| **SMMT** | Summit Therapeutics Inc. | `$22.61` | $18,082.66M | `$0.76` | `$0.67` | `$0.70` | **-2.91%** | `7.43%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **FUN** | Six Flags Entertainment Corp | `$9.58` | $980.13M | `$-47.73` | `$-60.39` | `$-22.78` | **NR** | `0.82%` | `4/9` | `4_CLUSTER_INSIDER_BUY` |
| **CGON** | CG Oncology, Inc. | `$75.95` | $6,783.77M | `$0.21` | `$10.66` | `$10.98` | **-2.79%** | `10.73%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **QNT** | Quantinuum Inc. | `$64.02` | $2,356.38M | `$51.73` | `$49.68` | `$-8.62` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR · 4_CLUSTER_INSIDER_BUY` |
| **RAPP** | Rapport Therapeutics, Inc. | `$22.75` | $1,348.61M | `$6.51` | `$6.41` | `$6.60` | **-8.99%** | `24.38%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **UBER** | Uber Technologies, Inc | `$61.67` | $125,923.85M | `$-4.01` | `$-11.87` | `$7.69` | **8.28%** | `-1.73%` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| **BLSM** | BlossomHill Therapeutics, In | `$13.27` | $421.79M | `$7.08` | `NR` | `$6.64` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR · 4_CLUSTER_INSIDER_BUY` |
| **FBIN** | Fortune Brands Innovations,  | `$45.61` | $5,403.67M | `$-19.94` | `$-15.91` | `NR` | **10.26%** | `-1.38%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **AMR** | Alpha Metallurgical Resource | `$151.32` | $1,916.02M | `$25.13` | `$7.16` | `$114.49` | **NR** | `-1.52%` | `4/9` | `4_CLUSTER_INSIDER_BUY` |
| **ANGX** | Angel Studios, Inc. | `$5.13` | $971.35M | `$-0.18` | `$-0.90` | `NR` | **NR** | `20.76%` | `4/9` | `4_CLUSTER_INSIDER_BUY` |
| **PMTS** | CPI Card Group Inc. | `$28.10` | $326.87M | `$-21.98` | `$-17.96` | `$-6.75` | **24.89%** | `2.15%` | `4/9` | `2_HIGH_FCF_TURNAROUND · 4_CLUSTER_INSIDER_BUY` |
| **JUSH** | Jushi Holdings Inc. | `NR` | NR | `$-1.11` | `$-2.53` | `$-1.37` | **NR** | `1.53%` | `3/9` | `4_CLUSTER_INSIDER_BUY` |
| **DMRA** | Damora Therapeutics, Inc. | `$34.99` | $2,166.05M | `$5.63` | `$7.99` | `$8.01` | **NR** | `4,564.27%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **CTEV** | Claritev Corp | `$23.72` | $405.01M | `$-276.41` | `$-280.77` | `$-256.48` | **-6.87%** | `3.32%` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| **CDNL** | Cardinal Infrastructure Grou | `$6.33` | $130.38M | `NR` | `NR` | `$1.53` | **-9.03%** | `NR` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **BSX** | BOSTON SCIENTIFIC CORP | `$47.05` | $68,197.72M | `$-8.20` | `$-7.88` | `$0.02` | **4.88%** | `-2.22%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **GLOO** | Gloo Holdings, Inc. | `$2.08` | $190.40M | `$-0.25` | `$-0.46` | `$-0.14` | **-33.70%** | `1,002.53%` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| **LWAY** | Lifeway Foods, Inc. | `$19.63` | $296.58M | `$-0.38` | `$-0.08` | `$4.52` | **-11.88%** | `-0.79%` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| **APLD** | Applied Digital Corp. | `$11.76` | $3,556.07M | `$-11.53` | `$-12.65` | `$5.12` | **NR** | `8.12%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| [**APTV**](https://bobmahalo.github.io/Single-Stock-Scan/APTV.html) | Aptiv PLC | `$37.58` | $7,607.32M | `$-24.82` | `$-15.92` | `$15.01` | **5.17%** | `-6.32%` | `8/9` | `3_CANNIBAL_BUYBACKS · 4_CLUSTER_INSIDER_BUY` |
| **ACDC** | ProFrac Holding Corp. | `$3.53` | $642.89M | `$-5.48` | `$-6.42` | `$0.71` | **-2.47%** | `0.69%` | `3/9` | `4_CLUSTER_INSIDER_BUY` |
| **TENX** | TENAX THERAPEUTICS, INC. | `$1.01` | $45.99M | `NR` | `$2.39` | `$2.39` | **NR** | `34.50%` | `NR/9` | `1_NET_CASH_FLOOR · 4_CLUSTER_INSIDER_BUY` |
| **INBX** | Inhibrx Biosciences, Inc. | `$74.96` | $1,107.09M | `$-5.55` | `$-6.72` | `$-5.81` | **-11.99%** | `1.55%` | `2/9` | `4_CLUSTER_INSIDER_BUY` |
| **GPUS** | Hyperscale Data, Inc. | `$0.13` | $19.98M | `$-0.04` | `$-1.04` | `$0.60` | **-630.92%** | `1,865.90%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **USAR** | USA Rare Earth, Inc. | `$6.09` | $1,745.26M | `$2.73` | `$-3.17` | `NR` | **NR** | `179.12%` | `3/9` | `4_CLUSTER_INSIDER_BUY` |
| **LOGC** | ContextLogic Holdings Inc. | `NR` | NR | `$-4.42` | `$-4.36` | `$-5.26` | **NR** | `23,867.00%` | `2/9` | `4_CLUSTER_INSIDER_BUY` |
| **DKS** | DICK'S SPORTING GOODS, INC. | `$127.23` | $10,964.17M | `$-65.10` | `$27.27` | `$38.06` | **3.39%** | `-1.08%` | `3/9` | `4_CLUSTER_INSIDER_BUY` |
| **HUBS** | HUBSPOT INC | `$160.99` | $7,862.18M | `$18.37` | `$4.63` | `$26.61` | **10.72%** | `-6.77%` | `6/9` | `3_CANNIBAL_BUYBACKS · 4_CLUSTER_INSIDER_BUY` |
| **XBP** | XBP Global Holdings, Inc. | `$2.85` | $40.52M | `$-24.55` | `$-41.39` | `$-33.50` | **-97.03%** | `-60.42%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **EQPT** | EquipmentShare.com Inc | `$18.36` | $4,149.36M | `$-20.63` | `$-17.15` | `$5.53` | **NR** | `193.51%` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| **CSQR** | Csquare, Inc. | `$17.61` | $2,934.42M | `$-24.84` | `$-28.83` | `$-1.18` | **NR** | `NR` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **MTDR** | Matador Resources Co | `$45.35` | $5,611.96M | `$-13.99` | `$-56.76` | `$46.32` | **NR** | `-0.42%` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| **TTMI** | TTM TECHNOLOGIES INC | `$68.74` | $7,243.51M | `$-8.35` | `$-5.30` | `$11.10` | **0.20%** | `1.98%` | `7/9` | `4_CLUSTER_INSIDER_BUY` |
| **MP** | MP Materials Corp. / DE | `$41.56` | $7,408.82M | `$-3.89` | `$1.30` | `$10.90` | **-7.25%** | `0.59%` | `3/9` | `4_CLUSTER_INSIDER_BUY` |

## Deep Tangible Book Discount (`TBV >= 80%` of Price — `181` Non-Cash-Floor Qualifiers)

| Ticker | Company | Price | Market Cap ($M) | TBV/Price % | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **EONR** | EON Resources Inc. | `$0.20` | $11.16M | **474.68%** | `$-0.16` | `$-0.74` | `$0.95` | `NR` | `1/9` | `—` |
| **PSEC** | PROSPECT CAPITAL CORP | `$1.25` | $696.24M | **412.95%** | `NR` | `NR` | `$5.16` | `NR` | `NR/9` | `—` |
| **TTGT** | TechTarget, Inc. | `$1.65` | $120.11M | **408.37%** | `$0.34` | `$-2.70` | `$6.74` | `6.37%` | `5/9` | `—` |
| **SGA** | SAGA COMMUNICATIONS INC | `$5.76` | $36.60M | **382.61%** | `$2.89` | `$-0.17` | `$22.04` | `-13.19%` | `NR/9` | `—` |
| **GWAV** | Greenwave Technology Solutio | `$1.40` | $4.18M | **381.63%** | `NR` | `NR` | `$5.34` | `NR` | `3/9` | `—` |
| **AWX** | AVALON HOLDINGS CORP | `$2.84` | $11.07M | **367.42%** | `$-5.89` | `$-7.57` | `$10.43` | `17.23%` | `5/9` | `—` |
| **ICMB** | Investcorp Credit Management | `$0.93` | $13.47M | **323.94%** | `NR` | `NR` | `$3.02` | `NR` | `NR/9` | `—` |
| **TLRY** | Tilray Brands, Inc. | `$1.74` | $257.15M | **322.20%** | `$0.34` | `$0.58` | `$5.61` | `NR` | `3/9` | `4_CLUSTER_INSIDER_BUY` |
| **AMPY** | Amplify Energy Corp. | `$3.44` | $137.61M | **303.93%** | `$0.11` | `$-2.63` | `$10.46` | `NR` | `7/9` | `—` |
| **REI** | RING ENERGY, INC. | `$0.95` | $248.82M | **297.14%** | `$-0.00` | `$-1.96` | `$2.84` | `NR` | `4/9` | `4_CLUSTER_INSIDER_BUY` |
| **AMS** | AMERICAN SHARED HOSPITAL SER | `$1.09` | $7.28M | **292.27%** | `$0.44` | `$-1.32` | `$3.19` | `NR` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| **BCIC** | BCP Investment Corp | `$5.02` | $62.20M | **261.55%** | `NR` | `NR` | `$13.13` | `NR` | `NR/9` | `—` |
| **CLW** | Clearwater Paper Corp | `$18.82` | $303.79M | **260.74%** | `$-35.73` | `$-14.60` | `$49.07` | `18.70%` | `6/9` | `4_CLUSTER_INSIDER_BUY` |
| **TPVG** | TriplePoint Venture Growth B | `$3.26` | $133.15M | **255.30%** | `NR` | `NR` | `$8.32` | `NR` | `NR/9` | `—` |
| **GTIM** | Good Times Restaurants Inc. | `$1.10` | $11.62M | **250.62%** | `NR` | `NR` | `$2.76` | `18.92%` | `NR/9` | `—` |
| **CION** | CION Investment Corp | `$5.42` | $266.68M | **243.54%** | `NR` | `NR` | `$13.20` | `NR` | `NR/9` | `—` |
| **AFCG** | Advanced Flower Capital Inc. | `$3.58` | $80.21M | **238.84%** | `NR` | `NR` | `$8.55` | `NR` | `NR/9` | `—` |
| **HFFG** | HF Foods Group Inc. | `$1.43` | $79.51M | **237.46%** | `NR` | `NR` | `$3.40` | `17.46%` | `4/9` | `—` |
| **OFS** | OFS Capital Corp | `$3.13` | $41.94M | **235.67%** | `NR` | `NR` | `$7.38` | `NR` | `NR/9` | `—` |
| **DJT** | Trump Media & Technology Gro | `$2.07` | $576.35M | **226.52%** | `$1.74` | `$-0.96` | `$4.69` | `-2.83%` | `NR/9` | `—` |
| **HOV** | HOVNANIAN ENTERPRISES INC | `$52.07` | $355.33M | **224.74%** | `NR` | `NR` | `$117.02` | `17.35%` | `NR/9` | `—` |
| [**LOVE**](https://bobmahalo.github.io/Single-Stock-Scan/LOVE.html) | Lovesac Co | `$6.10` | $86.63M | **218.85%** | `$-11.59` | `$-8.48` | `$13.35` | `19.45%` | `6/9` | `4_CLUSTER_INSIDER_BUY` |
| **PNNT** | PENNANTPARK INVESTMENT CORP | `$3.07` | $200.46M | **206.93%** | `NR` | `NR` | `$6.35` | `NR` | `NR/9` | `—` |
| **BSEM** | BioStem Technologies, Inc. | `$0.43` | $8.27M | **203.17%** | `$-0.01` | `$-0.48` | `$0.88` | `NR` | `NR/9` | `—` |
| **SCM** | Stellus Capital Investment C | `$6.12` | $172.46M | **202.56%** | `NR` | `NR` | `$12.40` | `NR` | `NR/9` | `—` |
| **NUS** | NU SKIN ENTERPRISES, INC. | `$5.20` | $253.13M | **200.04%** | `$-2.14` | `$-1.26` | `$10.40` | `-10.37%` | `7/9` | `—` |
| **CLNE** | Clean Energy Fuels Corp. | `$1.30` | $286.64M | **192.20%** | `$-0.75` | `$-0.62` | `$2.50` | `15.63%` | `4/9` | `2_HIGH_FCF_TURNAROUND · 4_CLUSTER_INSIDER_BUY` |
| **SHOE** | SHOE STATION GROUP INC | `$12.19` | $322.34M | **189.47%** | `$-9.38` | `$3.79` | `$23.10` | `14.22%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **ASIX** | AdvanSix Inc. | `$13.60` | $367.32M | **188.23%** | `$-14.37` | `$-16.92` | `$25.60` | `1.05%` | `NR/9` | `—` |
| **BKV** | BKV Corp | `$11.03` | $1,191.15M | **187.00%** | `$-12.84` | `$-15.87` | `$20.63` | `3.48%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| [**GCO**](https://bobmahalo.github.io/Single-Stock-Scan/GCO.html) | GENESCO INC | `$27.66` | $297.84M | **185.18%** | `$-60.27` | `$-30.88` | `$51.22` | `9.70%` | `7/9` | `3_CANNIBAL_BUYBACKS · 4_CLUSTER_INSIDER_BUY` |
| **PFX** | PhenixFIN Corp | `$47.00` | $90.25M | **183.35%** | `NR` | `NR` | `$86.17` | `NR` | `NR/9` | `—` |
| **NC** | NACCO INDUSTRIES INC | `$32.23` | $243.30M | **183.06%** | `$-8.81` | `$-0.50` | `$59.00` | `NR` | `5/9` | `—` |
| **RVII** | Robinhood Ventures Fund II | `$12.68` | $114.96M | **183.05%** | `NR` | `NR` | `$23.21` | `NR` | `NR/9` | `—` |
| **KSS** | KOHLS Corp | `$21.98` | $2,439.01M | **179.42%** | `$-29.50` | `$3.47` | `$39.44` | `NR` | `6/9` | `—` |
| [**DLTH**](https://bobmahalo.github.io/Single-Stock-Scan/DLTH.html) | DULUTH HOLDINGS INC. | `$2.72` | $96.20M | **177.47%** | `$-1.72` | `$-1.15` | `$4.83` | `66.40%` | `7/9` | `2_HIGH_FCF_TURNAROUND` |
| **INR** | INFINITY NATURAL RESOURCES,  | `$11.30` | $219.62M | **176.74%** | `$-26.49` | `$-33.27` | `$19.97` | `NR` | `7/9` | `4_CLUSTER_INSIDER_BUY` |
| **CHGG** | CHEGG, INC | `$0.58` | $64.42M | **174.74%** | `$0.28` | `$0.08` | `$1.01` | `-0.80%` | `5/9` | `—` |
| **CCAP** | Crescent Capital BDC, Inc. | `$10.21` | $376.20M | **173.56%** | `NR` | `NR` | `$17.72` | `NR` | `NR/9` | `—` |
| **HRZN** | Horizon Technology Finance C | `$3.21` | $209.08M | **173.21%** | `NR` | `NR` | `$5.56` | `NR` | `NR/9` | `—` |

---

<details markdown="1">
<summary><b>📖 Open SEC Data Lake Methodology, `68`-Column Schema Dictionary & Forensic Formulas (Click to Expand)</b></summary>

### 1. Why a Normalized SEC XBRL Data Lake?
Publicly traded U.S. companies file quarterly (`10-Q`) and annual (`10-K`) financial statements with the SEC using XBRL (`us-gaap` taxonomy). Because different CPA firms use different XBRL tags for identical economic concepts, raw SEC queries frequently return blank cells (`NR`). Our ingestion layer maps ranked tag hierarchies and derived accounting identities ([`xbrl_aliases.yaml`](https://bobmahalo.github.io/morning-briefing/data/xbrl_aliases.yaml)) across **`5,311` active `10-K`/`10-Q` SEC filers** (`3,885` operating companies + `1,426` Financials/REITs), computes discrete Q4 values ($\text{FY} - \text{YTD}_3$), applies 1,000x share-unit scaling guards, and exports **`68` standardized columns**.

### 2. Schema Separation: Un-Opinionated Building Blocks vs. Strategy Buckets

| Column Group | Column Names / Examples | Intended Use Case |
| :--- | :--- | :--- |
| **Identity & Classification (`Cols 1–8`)** | `Ticker`, `CIK`, `Company_Name`, `Exchange`, `SIC_Code`, `SIC_Description`, `Is_Financial_Or_REIT`, `Latest_Period_End` | Universe filtering, sector/SIC peer benchmarking, and filing freshness checks. |
| **Market Pricing & Enterprise Scale (`Cols 9–13`)** | `Share_Price`, `Google_Sheets_Live_Price_Formula`, `Shares_Outstanding_M`, `Market_Cap_M`, `Enterprise_Value_M` | Live valuation multiples and Google Sheets integration. |
| **Per-Share Liquidation Floors & Yields (`Cols 14–24`)** | `Net_Cash_Ex_Debt_Per_Share`, `Graham_NCAV_Per_Share`, `Tangible_Book_Per_Share`, `FCF_Per_Share_TTM`, `FCF_to_Price_Yield_Pct`, `EBIT_to_EV_Yield_Pct` | Downside floor anchoring and inverted yield ranking (avoids negative-denominator P/E distortion). |
| **Raw TTM Flow & Balance Sheet Totals (`Cols 25–39`)** | `Revenue_TTM_M`, `Operating_Income_TTM_M`, `Net_Income_TTM_M`, `Operating_Cash_Flow_TTM_M`, `Free_Cash_Flow_TTM_M`, `Total_Cash_M`, `Total_Debt_M`, `Total_Liabilities_M`, `Stock_Buybacks_TTM_M`, `Stock_Issued_TTM_M`, `Dividends_Paid_TTM_M` | Raw dollar building blocks ($M) so external quants can construct any custom formula without re-parsing SEC filings. |
| **Efficiency, Growth & Share Dilution (`Cols 40–50`)** | `Gross_Margin_TTM_Pct`, `Operating_Margin_TTM_Pct`, `ROIC_TTM_Pct`, `ROIC_5Y_Median_Pct`, `Current_Ratio`, `Revenue_5Y_CAGR_Pct`, `Share_Count_1Y_Change_Pct`, `Share_Count_5Y_CAGR_Pct`, `Shareholder_Yield_Pct` | Quality compounder screening, capital allocation audits, and cannibal buyback tracking. |
| **Forensic Accounting & Insider Flow (`Cols 51–60`)** | `Piotroski_F_Score`, `Altman_Z_Score`, `Altman_Zone`, `Beneish_M_Score`, `SBC_Pct_OCF_TTM`, `Insider_Open_Market_Buys_12M`, `Insider_C_Suite_Buyers_12M`, `Insider_Net_Buy_USD_12M` | Solvency verification, earnings manipulation screening, and OpenInsider Form 4 cluster tracking. |
| **Optional Strategy Sieves (`Cols 61–68`)** | `Is_Dilution_Vampire` (`496` flagged), `Bucket_1_Net_Cash_Floor` (`151`), `Bucket_2_High_FCF_Turnaround` (`115`), `Bucket_3_Cannibal_Buybacks` (`298`), `Bucket_4_Cluster_Insider_Buy` (`284`), `Buckets_Count` | Optional deep-value hunting buckets feeding our `24`-stock Stage 1 Convergence Shortlist. |

### 3. Core Mathematical & Forensic Formulas

| Metric | Exact Mathematical Formula | Institutional Interpretation |
| :--- | :--- | :--- |
| **Net Cash (Ex-Debt) / Share** | $$\frac{\text{Cash \& ST Investments} - \text{Total Debt}}{N_{\text{diluted}}}$$ | Hard net cash cushion per share after extinguishing 100% of funded debt. |
| **Graham NCAV / Share** | $$\frac{\text{Current Assets} - \text{Total Liabilities} - \text{Preferred Stock}}{N_{\text{diluted}}}$$ | Benjamin Graham Net-Net liquidation floor (strict arbitrage requires $P \le 0.67 \times \text{NCAV}$). |
| **Tangible Book Value (TBV) / Share** | $$\frac{\text{Stockholders' Equity} - \text{Goodwill} - \text{Intangibles}}{N_{\text{diluted}}}$$ | Physical net worth per share stripping out M&A accounting goodwill. |
| **Altman Z-Score (5-Factor)** | $$Z = 1.2 X_1 + 1.4 X_2 + 3.3 X_3 + 0.6 X_4 + 0.999 X_5$$ | Solvency index across Operating Universe (`> 2.99` Safe, `1.81–2.99` Grey, `< 1.81` Distress). |
| **Period-Locked Flows & CapEx Guard** | $\text{FCF}_t = \text{OCF}_t - \text{CapEx}_t \le \text{OCF}_t$ (same column `TTM` or `FY`) | Zero stale-FY backfill onto active TTM rows; fails closed (`FCF = NR`) on missing or negative same-period CapEx. |
| **Bucket 1 vs. Deep TBV Split** | `Bucket_1`: Net Cash `>= 50%` (`NCAV > 0`) or NCAV `>= 50%`; Deep TBV (`>= 80%`) tracked separately | Keeps leveraged asset discounts out of liquid cash floors while surfacing `181` Deep TBV names separately. |
| **Step A Dilution Quarantine** | (`FCF < 0` & `1Y Shares > +15%` or `Stock_Issued >= 10% MCap` or `< 4Q` runway) or (`OCF < 0` & `Beneish M > -1.78`) | Quarantines `496` chronic equity diluters (`Is_Dilution_Vampire = True`). |

</details>
