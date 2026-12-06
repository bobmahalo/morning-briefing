# 🗄️ Open SEC XBRL Data Lake & Wide-Net Market Scanner
**Generated:** 2026-12-06 15:53 UTC | **Coverage:** `5,345` Active `10-K`/`10-Q` Operating Companies (`68` Normalized Columns) | **Quotes:** `2026-12-06 13:46:30 UTC` (`Fresh`)

[☕ Daily Morning Briefing](https://bobmahalo.github.io/morning-briefing/) | [⚡ TL;DR](https://bobmahalo.github.io/morning-briefing/TLDR.html) | [📈 $100K Model Portfolio](https://bobmahalo.github.io/morning-briefing/PORTFOLIO.html) | [🎯 Tactical Dip Radar](https://bobmahalo.github.io/morning-briefing/TACTICAL_DIP.html) | [🗂️ Single Stock Directory](https://bobmahalo.github.io/Single-Stock-Scan/)  
[🎓 Master Curriculum](https://bobmahalo.github.io/morning-briefing/CURRICULUM.html) | [🔬 SSR Executive Curriculum](https://bobmahalo.github.io/morning-briefing/SSR_CURRICULUM.html) | [📘 Tactical Dip Curriculum](https://bobmahalo.github.io/morning-briefing/TACTICAL_CURRICULUM.html) | [🗄️ Open SEC Data Lake](https://bobmahalo.github.io/morning-briefing/DATA_LAKE.html)

> **🏛️ True Stock Ownership & Custody Education:** Holding shares in broker "Street Name" means you only hold a beneficial entitlement while Cede & Co. holds legal title. Learn how Direct Registration (DRS) protects your shares from broker insolvency and short-lending at **[WhyDRS.org](https://www.whydrs.org)** ([Advocacy](https://www.whydrs.org/advocacy) | [Free Resources](https://www.whydrs.org/free-resources)).

> **Disclaimer:** *This report and open dataset are for educational and informational purposes only and do not constitute financial advice. The author is not a licensed financial advisor. All investments carry risk, and you should conduct your own due diligence before making any financial decisions.*

## 1. Centralized SEC XBRL Data Lake (Direct Download & Query Endpoints)

Instead of burning paid API tokens querying slow-moving quarterly balance sheets one ticker at a time, this repository compiles the SEC EDGAR nightly bulk archives (`companyfacts.zip` + `submissions.zip`, `~2.8 GB` raw XBRL) through a deterministic CPA tag-fallback normalizer into a compact **`~2.6 MB`** dataset covering **`5,345` `10-K`/`10-Q` companies** across **`68` columns**. `SIC 6000–6799` Financials & REITs are retained in the master table (`Is_Financial_Or_REIT = True`) while excluded from operating Hunting Buckets and Stage 1 (alongside stale or deregistered/regime-shifted filers) and surfaced separately in `Financial_REIT_Signals.csv` (`235` pinned signals). Updated every weekend.

| Dataset Artifact | Scope & Row Count | Format | Direct Download / Query Link | Raw GitHub Endpoint (For Scripts & Bots) |
| :--- | :--- | :---: | :---: | :---: |
| **Master Universe (All Scanned Filers)** | `5,345` rows × `68` cols | `CSV` | [📥 Download CSV](https://bobmahalo.github.io/morning-briefing/data/Master_Universe_All_Stocks.csv) | [`raw/.../Master_Universe_All_Stocks.csv`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/Master_Universe_All_Stocks.csv) |
| **Master Universe SQLite Database** | `5,345` rows (`master_universe` table) | `SQLite3` | [📥 Download SQLite](https://bobmahalo.github.io/morning-briefing/data/master_universe.sqlite) | [`raw/.../master_universe.sqlite`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/master_universe.sqlite) |
| **Non-Dilutive Operating Hunting Buckets** | `769` fresh operating rows (`>= 1` bucket, non-Fin/REIT) | `CSV` | [📥 Download CSV](https://bobmahalo.github.io/morning-briefing/data/Hunting_Buckets_Sub5_and_DeepValue.csv) | [`raw/.../Hunting_Buckets_Sub5_and_DeepValue.csv`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/Hunting_Buckets_Sub5_and_DeepValue.csv) |
| **Stage 1 Forensic Convergence Shortlist** | `25` fresh operating multi-bucket survivors | `CSV` | [📥 Download CSV](https://bobmahalo.github.io/morning-briefing/data/Stage1_Convergence_Shortlist.csv) | [`raw/.../Stage1_Convergence_Shortlist.csv`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/Stage1_Convergence_Shortlist.csv) |
| **Financials & REITs Pinned Signals** | `235` fresh `SIC 6000–6799` buyback/insider signals | `CSV` | [📥 Download CSV](https://bobmahalo.github.io/morning-briefing/data/Financial_REIT_Signals.csv) | [`raw/.../Financial_REIT_Signals.csv`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/Financial_REIT_Signals.csv) |
| **CPA XBRL Tag Fallback Dictionary** | Ranked `us-gaap` aliases & derived identities | `YAML` | [📥 View YAML](https://bobmahalo.github.io/morning-briefing/data/xbrl_aliases.yaml) | [`raw/.../xbrl_aliases.yaml`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/xbrl_aliases.yaml) |

<details markdown="1">
<summary>⚡ <b>Quick-Start Code Snippets: Query All `5,345` Stocks in 1 Line (Python, SQLite, Google Sheets — Zero API Tokens)</b></summary>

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
> Every weekend, the bulk scanner rebuilds all `5,345` rows from scratch out of the SEC EDGAR bulk archives. If a contributor manually edits a CSV, the next weekend refresh will overwrite it—and manual CSV edits cannot be audited for lookahead bias or unit errors.

| Contribution Type | Where It Lives in the Pipeline | How to Propose an Upgrade | Community Benefit |
| :--- | :--- | :--- | :--- |
| **1. Missing CPA XBRL Tag Fallback** | [`xbrl_aliases.yaml`](https://bobmahalo.github.io/morning-briefing/data/xbrl_aliases.yaml) | Identify a ticker where a standard GAAP line item shows `NR` due to an unusual CPA taxonomy tag and submit the `us-gaap:TagName` rank order. | Eliminates blank cells across all filers using that accounting convention. |
| **2. New Un-Opinionated Fundamental Column** | `models/wide_net_scoreboard.py` | Propose a deterministic accounting ratio or balance-sheet metric built from SEC `10-K`/`10-Q` line items (e.g., Interest Coverage, Cash Conversion Cycle, Gross Profitability). | Once verified by `pytest`, our weekend engine compiles and hosts your column across all `5,345` stocks automatically every week. |
| **3. Custom Strategy Sieve / Factor Idea** | Community Discussion / PR | Use Columns `1–60` (pure fundamentals & forensics) to test your own risk-tolerance rules, then share high-signal mathematical sieves for review. | Shared alpha discovery without duplicating `2.8 GB` SEC data pulls. |

</details>

---

## 2. Wide-Net Market Scanner: Universe Health & 4 Hunting Buckets

- **Total Operating `10-K`/`10-Q` Companies Scanned:** `5,345` (`4,858` non-dilutive operating filers + `487` quarantined by Step A Dilution Sieve)
- **Companies with Live Exchange Price:** `4,336` (`1,140` trading at `<= $5.00/sh`)
- **Stage 1 Multi-Bucket Forensic Survivors:** `25` companies passing all binary solvency, dilution, and F-Score gates

### Summary of the 4 Hunting Buckets

| Hunting Bucket | Total Qualifiers | Sub-$5.00 (`<= $5`) | `$5.01 - $20.00` | `> $20.00` |
| :--- | ---: | ---: | ---: | ---: |
| **1. Net Cash Floor / Graham NCAV (`Bucket_1_Net_Cash_Floor`)** | **135** | `75` | `50` | `10` |
| **2. High-FCF Deep Value Turnaround (`Bucket_2_High_FCF_Turnaround`)** | **123** | `29` | `43` | `51` |
| **3. Cannibal Share Buybacks (`Bucket_3_Cannibal_Buybacks`)** | **302** | `8` | `47` | `247` |
| **4. C-Suite / Cluster Insider Buying (`Bucket_4_Cluster_Insider_Buy`)** | **384** | `146` | `108` | `118` |
| **Supplemental: Deep Tangible Book Discount (`TBV >= 80%`, Ex-Bucket 1)** | **167** | `46` | `71` | `50` |

## Bucket 1: Net Cash Floor & Graham NCAV (`Bucket_1_Net_Cash_Floor`)

| Ticker | Company | Price | Market Cap ($M) | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | 1Y Shares % | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **ENSC** | Ensysce Biosciences, Inc. | `$0.31` | $6.10M | `$1.52` | `$1.39` | `$1.41` | **NR** | `449.43%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **WETH** | Wetouch Technology Inc. | `$0.84` | $37.32M | `$3.81` | `$3.97` | `$4.32` | **NR** | `272.29%` | `5/9` | `1_NET_CASH_FLOOR` |
| **MSAI** | MultiSensor AI Holdings, Inc | `$2.58` | $5.72M | `$9.15` | `$10.17` | `$12.05` | **NR** | `-95.78%` | `3/9` | `1_NET_CASH_FLOOR` |
| **CTNT** | CHEETAH NET SUPPLY CHAIN SER | `$1.54` | $4.13M | `$4.83` | `$32.40` | `$32.67` | **NR** | `66.91%` | `4/9` | `1_NET_CASH_FLOOR` |
| **KLRS** | Kalaris Therapeutics, Inc. | `$1.18` | $28.09M | `$3.42` | `$1.83` | `$1.99` | **NR** | `27.28%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **PHUN** | Phunware, Inc. | `$1.52` | $31.53M | `$4.17` | `$3.94` | `$3.96` | **NR** | `2.42%` | `2/9` | `1_NET_CASH_FLOOR` |
| **PLRX** | PLIANT THERAPEUTICS, INC. | `$0.67` | $41.75M | `$1.83` | `$1.63` | `$2.04` | **-159.97%** | `0.88%` | `2/9` | `1_NET_CASH_FLOOR` |
| **SRXH** | SRX Global Inc. | `$0.78` | $15.90M | `$1.89` | `$3.10` | `$3.11` | **NR** | `3,258.64%` | `2/9` | `1_NET_CASH_FLOOR` |
| **PEW** | GrabAGun Digital Holdings In | `$1.37` | $40.54M | `$2.99` | `$2.84` | `$3.38` | **-45.13%** | `-1.41%` | `3/9` | `1_NET_CASH_FLOOR` |
| **XLO** | Xilio Therapeutics, Inc. | `$8.02` | $56.65M | `$16.45` | `$8.48` | `$9.66` | **-101.72%** | `-86.54%` | `5/9` | `1_NET_CASH_FLOOR` |
| **AIFA** | All In FutureTech Alliance,  | `$3.14` | $20.16M | `$6.15` | `$3.08` | `$4.26` | **NR** | `-83.11%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **BCYC** | BICYCLE THERAPEUTICS PLC | `$3.35` | $234.43M | `$6.52` | `$6.80` | `$7.22` | **-75.52%** | `0.98%` | `1/9` | `1_NET_CASH_FLOOR` |
| **CLYD** | Clywedog Therapeutics Holdin | `$5.65` | $20.44M | `$10.86` | `$9.14` | `$10.62` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR` |
| **SGLY** | Singularity Future Technolog | `$4.69` | $26.26M | `$8.73` | `$8.02` | `$8.22` | **NR** | `-23.22%` | `1/9` | `1_NET_CASH_FLOOR` |
| **FBIO** | Fortress Biotech, Inc. | `$2.05` | $69.18M | `$3.58` | `$3.18` | `$4.74` | **NR** | `1.95%` | `4/9` | `1_NET_CASH_FLOOR | 4_CLUSTER_INSIDER_BUY` |
| **SCYX** | SCYNEXIS INC | `$2.66` | $26.48M | `$4.56` | `$4.16` | `$5.93` | **NR** | `-76.28%` | `4/9` | `1_NET_CASH_FLOOR` |
| **MRLN** | Merlin, Inc. | `$0.92` | $94.93M | `$1.54` | `$1.21` | `$-0.25` | **NR** | `45.22%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **INVE** | INVE Technologies, Inc. | `$2.15` | $51.30M | `$3.60` | `$3.38` | `$5.49` | **NR** | `0.44%` | `3/9` | `1_NET_CASH_FLOOR` |
| **IMA** | ImageneBio, Inc. | `$4.10` | $51.07M | `$6.71` | `$9.33` | `$10.29` | **NR** | `11.40%` | `3/9` | `1_NET_CASH_FLOOR` |
| **RNA** | Atrium Therapeutics, Inc. | `$7.17` | $154.67M | `$10.73` | `$9.23` | `$9.50` | **-40.18%** | `-0.40%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **ZEO** | Zeo Energy Corp. | `$0.28` | $1.55M | `$0.41` | `$1.65` | `$-0.98` | **44.68%** | `NR` | `4/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND` |
| **MYPS** | PLAYSTUDIOS, Inc. | `$5.24` | $63.05M | `$7.59` | `$6.29` | `$8.07` | **32.16%** | `-4.18%` | `5/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS` |
| **JANX** | Janux Therapeutics, Inc. | `$10.81` | $661.39M | `$15.12` | `$14.50` | `$14.90` | **-8.19%** | `1.72%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **JAGU** | Jaguar Uranium Corp. | `$0.64` | $12.98M | `$0.88` | `$0.80` | `$1.20` | **NR** | `123.53%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **EROC** | ERock, Inc. | `$7.93` | $382.26M | `$10.61` | `$2.11` | `NR` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR` |
| **NNDM** | Nano Dimension Ltd. | `$1.18` | $232.92M | `$1.56` | `$1.98` | `$2.78` | **NR** | `-4.32%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **ALDX** | Aldeyra Therapeutics, Inc. | `$0.91` | $54.82M | `$1.15` | `$0.58` | `$0.58` | **NR** | `0.32%` | `NR/9` | `1_NET_CASH_FLOOR | 4_CLUSTER_INSIDER_BUY` |
| **MED** | MEDIFAST INC | `$11.57` | $129.38M | `$13.58` | `$12.74` | `$16.12` | **-2.99%** | `1.74%` | `4/9` | `1_NET_CASH_FLOOR` |
| **YARW** | Yarrow Bioscience, Inc. | `$16.70` | $254.42M | `$17.97` | `$17.55` | `$17.56` | **NR** | `-8.58%` | `1/9` | `1_NET_CASH_FLOOR` |
| **LAB** | STANDARD BIOTOOLS INC. | `$19.92` | $224.69M | `$21.31` | `$37.03` | `$49.27` | **-29.22%** | `2.66%` | `4/9` | `1_NET_CASH_FLOOR | 4_CLUSTER_INSIDER_BUY` |
| **ELOX** | Eloxx Pharmaceuticals, Inc. | `$13.05` | $53.33M | `$13.77` | `$10.05` | `$10.05` | **NR** | `1,787.34%` | `2/9` | `1_NET_CASH_FLOOR` |
| **NNE** | Nano Nuclear Energy Inc. | `$9.97` | $538.19M | `$10.38` | `$10.35` | `$11.00` | **NR** | `36.84%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **MBLY** | Mobileye Global Inc. | `$5.04` | $1,270.85M | `$5.09` | `$5.76` | `$9.19` | **24.94%** | `16.85%` | `5/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND | 4_CLUSTER_INSIDER_BUY` |
| **NB** | NIOCORP DEVELOPMENTS LTD | `$2.75` | $402.80M | `$2.75` | `$2.59` | `$2.93` | **NR** | `22.71%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **LGL** | LGL GROUP INC | `$6.97` | $87.92M | `$6.89` | `$6.86` | `$6.81` | **NR** | `128.02%` | `4/9` | `1_NET_CASH_FLOOR` |
| **CLIR** | ClearSign Technologies Corp | `$1.56` | $10.62M | `$1.49` | `$1.41` | `NR` | **NR** | `-87.22%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **KROS** | Keros Therapeutics, Inc. | `$13.05` | $256.10M | `$12.45` | `$13.22` | `$14.22` | **-18.85%** | `-35.59%` | `6/9` | `1_NET_CASH_FLOOR` |
| **AMWL** | American Well Corp | `$11.12` | $189.70M | `$10.48` | `$9.69` | `$9.20` | **-10.19%** | `5.21%` | `5/9` | `1_NET_CASH_FLOOR` |
| **QNT** | Quantinuum Inc. | `$56.12` | $2,065.60M | `$51.73` | `$49.68` | `$-8.62` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR | 4_CLUSTER_INSIDER_BUY` |
| **RXST** | RxSight, Inc. | `$6.82` | $285.96M | `$5.83` | `$5.47` | `$6.08` | **6.52%** | `1.98%` | `3/9` | `1_NET_CASH_FLOOR` |

## Bucket 2: High-FCF Deep Value Turnarounds (`Bucket_2_High_FCF_Turnaround`)

| Ticker | Company | Price | Market Cap ($M) | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | 1Y Shares % | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| [**SNDK**](https://bobmahalo.github.io/Single-Stock-Scan/SNDK.html) | Sandisk Corp | `$98.41` | $14,002.70M | `$34.68` | `$54.07` | `$92.34` | **124.01%** | `-2.91%` | `7/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND` |
| **MKTW** | MARKETWISE, INC. | `$19.54` | $57.35M | `$7.34` | `$-124.76` | `$-23.43` | **90.86%** | `12.97%` | `3/9` | `2_HIGH_FCF_TURNAROUND` |
| **FLUX** | Flux Power Holdings, Inc. | `$0.26` | $5.63M | `$-0.36` | `$-0.17` | `$-0.05` | **88.22%** | `2.92%` | `3/9` | `2_HIGH_FCF_TURNAROUND` |
| **EBS** | Emergent BioSolutions Inc. | `$5.27` | $270.96M | `$-6.57` | `$-2.41` | `$1.18` | **69.53%** | `-2.10%` | `7/9` | `2_HIGH_FCF_TURNAROUND` |
| [**CRMD**](https://bobmahalo.github.io/Single-Stock-Scan/CRMD.html) | CorMedix Inc. | `$5.70` | $453.36M | `$4.42` | `$0.59` | `$1.05` | **67.90%** | `0.95%` | `6/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND | 4_CLUSTER_INSIDER_BUY` |
| **CMTL** | COMTECH TELECOMMUNICATIONS C | `$1.11` | $33.60M | `$0.74` | `$-6.36` | `$-4.55` | **66.03%** | `1.50%` | `5/9` | `2_HIGH_FCF_TURNAROUND` |
| **PLTK** | Playtika Holding Corp. | `$2.01` | $769.18M | `$-5.03` | `$-7.61` | `$-6.27` | **62.57%** | `1.76%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| **KODK** | EASTMAN KODAK CO | `$8.28` | $806.81M | `$2.02` | `$-0.18` | `$6.41` | **57.63%** | `20.97%` | `6/9` | `2_HIGH_FCF_TURNAROUND` |
| [**CRWS**](https://bobmahalo.github.io/Single-Stock-Scan/CRWS.html) | CROWN CRAFTS INC | `$2.35` | $25.49M | `$-1.25` | `$2.00` | `$3.26` | **55.04%** | `1.58%` | `NR/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND` |
| **COLL** | COLLEGIUM PHARMACEUTICAL, IN | `$24.19` | $751.71M | `$-5.16` | `$-38.22` | `$-33.21` | **44.74%** | `-1.69%` | `5/9` | `2_HIGH_FCF_TURNAROUND` |
| **ZEO** | Zeo Energy Corp. | `$0.28` | $1.55M | `$0.41` | `$1.65` | `$-0.98` | **44.68%** | `NR` | `4/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND` |
| [**DXC**](https://bobmahalo.github.io/Single-Stock-Scan/DXC.html) | DXC Technology Co | `$15.76` | $2,450.22M | `$-13.47` | `$-25.16` | `$16.27` | **42.04%** | `-10.72%` | `6/9` | `2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS` |
| [**DLTH**](https://bobmahalo.github.io/Single-Stock-Scan/DLTH.html) | DULUTH HOLDINGS INC. | `$4.15` | $150.98M | `$-1.71` | `$-0.99` | `$4.88` | **38.11%** | `4.98%` | `7/9` | `2_HIGH_FCF_TURNAROUND` |
| **SENEA** | Seneca Foods Corp | `$35.96` | $245.86M | `$-4.54` | `$46.62` | `$117.32` | **37.07%** | `-1.61%` | `NR/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND` |
| **DK** | Delek US Holdings, Inc. | `$56.04` | $3,396.82M | `$-34.91` | `$-54.27` | `NR` | **35.37%** | `0.94%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| **PBF** | PBF Energy Inc. | `$61.24` | $7,517.61M | `$-1.12` | `$-8.95` | `$64.81` | **34.92%** | `4.07%` | `3/9` | `2_HIGH_FCF_TURNAROUND` |
| **VSNT** | Versant Media Group, Inc. | `$34.68` | $4,804.50M | `$-13.53` | `$-14.55` | `$-0.65` | **34.13%** | `-3.91%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| [**UFI**](https://bobmahalo.github.io/Single-Stock-Scan/UFI.html) | UNIFI INC | `$5.67` | $105.40M | `$-3.81` | `$3.31` | `NR` | **33.17%** | `1.24%` | `6/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND` |
| **MYPS** | PLAYSTUDIOS, Inc. | `$5.24` | $63.05M | `$7.59` | `$6.29` | `$8.07` | **32.16%** | `-4.18%` | `5/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS` |
| **PARR** | PAR PACIFIC HOLDINGS, INC. | `$65.14` | $3,262.01M | `$-2.51` | `$5.56` | `$43.80` | **31.48%** | `-0.43%` | `6/9` | `2_HIGH_FCF_TURNAROUND` |
| **TBLA** | Taboola.com Ltd. | `$2.00` | $573.03M | `$-0.09` | `$-0.34` | `$1.31` | **30.52%** | `-6.50%` | `5/9` | `2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS` |
| **LCUT** | LIFETIME BRANDS, INC | `$7.25` | $166.64M | `$-8.33` | `$-1.23` | `$3.49` | **30.44%** | `1.45%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| **MSGM** | Motorsport Games Inc. | `$3.36` | $18.03M | `$0.70` | `$0.47` | `$0.34` | **29.15%** | `-1.67%` | `5/9` | `2_HIGH_FCF_TURNAROUND | 4_CLUSTER_INSIDER_BUY` |
| **IMXI** | International Money Express, | `$5.47` | $165.45M | `$0.63` | `$0.45` | `$3.18` | **28.81%** | `1.69%` | `NR/9` | `2_HIGH_FCF_TURNAROUND` |
| [**NRDS**](https://bobmahalo.github.io/Single-Stock-Scan/NRDS.html) | NERDWALLET, INC. | `$7.88` | $509.84M | `$1.03` | `$2.01` | `$3.11` | **28.64%** | `-15.86%` | `NR/9` | `2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS` |
| **IPM** | INTELLIGENT PROTECTION MANAG | `$1.67` | $15.09M | `$0.71` | `$-0.11` | `$0.47` | **28.38%** | `-0.55%` | `5/9` | `2_HIGH_FCF_TURNAROUND | 4_CLUSTER_INSIDER_BUY` |
| **JVA** | COFFEE HOLDING CO INC | `$4.99` | $28.46M | `$-0.21` | `$4.29` | `$5.43` | **28.03%** | `0.00%` | `2/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND` |
| **GDRX** | GoodRx Holdings, Inc. | `$2.26` | $791.13M | `$-0.46` | `$-0.10` | `$0.75` | **27.60%** | `0.65%` | `6/9` | `2_HIGH_FCF_TURNAROUND` |
| **DSP** | Viant Technology Inc. | `$11.59` | $245.97M | `$7.64` | `$7.99` | `$3.88` | **27.35%** | `10.66%` | `7/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND` |
| **VHI** | VALHI INC /DE/ | `$15.42` | $436.71M | `$-12.64` | `$2.67` | `$24.45` | **27.16%** | `0.07%` | `3/9` | `2_HIGH_FCF_TURNAROUND` |
| **IMMR** | IMMERSION CORP | `$6.90` | $229.06M | `$4.17` | `$5.82` | `$6.92` | **26.69%** | `2.11%` | `5/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND` |
| **ADT** | ADT Inc. | `$9.94` | $7,257.83M | `$-10.47` | `$-15.53` | `$-8.38` | **26.56%** | `NR` | `7/9` | `2_HIGH_FCF_TURNAROUND` |
| [**M**](https://bobmahalo.github.io/Single-Stock-Scan/M.html) | Macy's, Inc. | `$20.50` | $5,312.45M | `$-16.73` | `$-16.93` | `$13.76` | **26.50%** | `-2.53%` | `7/9` | `2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS` |
| **HBB** | Hamilton Beach Brands Holdin | `$30.48` | $410.14M | `$2.04` | `$10.43` | `$15.88` | **26.14%** | `-0.38%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| **HCAT** | Health Catalyst, Inc. | `$1.33` | $101.29M | `$0.83` | `$0.54` | `$1.11` | **25.38%** | `7.67%` | `4/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND` |
| **YELP** | YELP INC | `$19.10` | $1,040.81M | `$0.43` | `$-0.31` | `$4.26` | **25.27%** | `-11.38%` | `7/9` | `2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS` |
| **PMTS** | CPI Card Group Inc. | `$27.80` | $323.38M | `$-21.98` | `$-17.96` | `$-6.75` | **25.15%** | `2.15%` | `4/9` | `2_HIGH_FCF_TURNAROUND | 4_CLUSTER_INSIDER_BUY` |
| **PBI** | PITNEY BOWES INC /DE/ | `$14.86` | $2,013.66M | `$-12.71` | `$-20.54` | `$-11.71` | **25.06%** | `-15.76%` | `6/9` | `2_HIGH_FCF_TURNAROUND` |
| **PXED** | Phoenix Education Partners,  | `$19.20` | $704.19M | `$2.63` | `$2.98` | `$6.98` | **24.97%** | `1.99%` | `5/9` | `2_HIGH_FCF_TURNAROUND` |
| **MBLY** | Mobileye Global Inc. | `$5.04` | $1,270.85M | `$5.09` | `$5.76` | `$9.19` | **24.94%** | `16.85%` | `5/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND | 4_CLUSTER_INSIDER_BUY` |

## Bucket 3: Cannibal Buybacks (`Bucket_3_Cannibal_Buybacks`)

| Ticker | Company | Price | Market Cap ($M) | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | 1Y Shares % | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **AMCX** | AMC Global Media Inc. | `$9.33` | $390.43M | `$-31.01` | `$-35.26` | `$12.86` | **24.61%** | `-25.64%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **BTMD** | biote Corp. | `$0.95` | $26.17M | `$-4.34` | `$-4.29` | `$-2.72` | **28.31%** | `-25.32%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **IBTA** | Ibotta, Inc. | `$58.39` | $1,363.35M | `$5.34` | `$5.21` | `$10.21` | **5.98%** | `-20.52%` | `4/9` | `3_CANNIBAL_BUYBACKS` |
| **FOUR** | Shift4 Payments, Inc. | `$42.90` | $3,215.10M | `$-57.35` | `$-67.53` | `$-17.16` | **19.41%** | `-20.08%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **PAYC** | Paycom Software, Inc. | `$249.01` | $11,214.11M | `$-13.98` | `$-21.99` | `$13.95` | **5.88%** | `-19.97%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **YEXT** | Yext, Inc. | `$7.44` | $736.40M | `$-1.36` | `$-2.52` | `$-0.76` | **7.19%** | `-19.68%` | `7/9` | `3_CANNIBAL_BUYBACKS | 4_CLUSTER_INSIDER_BUY` |
| **PRKS** | United Parks & Resorts Inc. | `$38.09` | $1,730.70M | `$-52.10` | `$-64.88` | `$-13.19` | **8.68%** | `-16.71%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **ZD** | ZIFF DAVIS, INC. | `$51.34` | $1,699.64M | `$15.54` | `$8.40` | `$18.25` | **6.38%** | `-16.21%` | `7/9` | `3_CANNIBAL_BUYBACKS` |
| **PINS** | PINTEREST, INC. | `$21.55` | $12,556.15M | `$-2.69` | `$1.18` | `$4.37` | **10.05%** | `-16.11%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| [**NRDS**](https://bobmahalo.github.io/Single-Stock-Scan/NRDS.html) | NERDWALLET, INC. | `$7.88` | $509.84M | `$1.03` | `$2.01` | `$3.11` | **28.64%** | `-15.86%` | `NR/9` | `2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS` |
| **BFAM** | BRIGHT HORIZONS FAMILY SOLUT | `$49.05` | $2,351.02M | `$-41.52` | `$-50.00` | `$-22.54` | **10.77%** | `-15.25%` | `8/9` | `3_CANNIBAL_BUYBACKS` |
| **DBX** | DROPBOX, INC. | `$36.84` | $8,292.68M | `$-14.49` | `$-16.59` | `$-11.89` | **11.04%** | `-15.09%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **CRM** | Salesforce, Inc. | `$182.81` | $145,516.76M | `$-44.07` | `$-64.87` | `$-36.35` | **9.93%** | `-15.05%` | `7/9` | `3_CANNIBAL_BUYBACKS` |
| **PD** | PagerDuty, Inc. | `$14.68` | $1,145.84M | `$-2.26` | `$-1.33` | `$1.13` | **10.27%** | `-14.95%` | `7/9` | `3_CANNIBAL_BUYBACKS` |
| **DIN** | Dine Brands Global, Inc. | `$37.04` | $455.41M | `$-126.31` | `$-143.12` | `$-86.47` | **11.73%** | `-14.76%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **PGNY** | Progyny, Inc. | `$36.78` | $2,708.75M | `$1.24` | `$2.75` | `$5.35` | **6.63%** | `-14.57%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| [**HOG**](https://bobmahalo.github.io/Single-Stock-Scan/HOG.html) | HARLEY-DAVIDSON, INC. | `$34.57` | $3,491.31M | `$-3.41` | `$2.82` | `$29.39` | **8.93%** | `-14.52%` | `8/9` | `3_CANNIBAL_BUYBACKS | 4_CLUSTER_INSIDER_BUY` |
| **CHTR** | CHARTER COMMUNICATIONS, INC. | `$151.03` | $17,662.12M | `$-922.84` | `$-1,217.90` | `$-160.46` | **22.25%** | `-14.26%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **BILL** | BILL Holdings, Inc. | `$62.08` | $5,331.62M | `$-27.54` | `$6.49` | `$8.80` | **7.76%** | `-14.25%` | `4/9` | `3_CANNIBAL_BUYBACKS` |
| **MIDD** | MIDDLEBY Corp | `$134.13` | $5,842.10M | `$-40.28` | `$-33.88` | `$-18.52` | **6.37%** | `-13.53%` | `4/9` | `3_CANNIBAL_BUYBACKS` |
| **CPRI** | Capri Holdings Ltd | `$18.03` | $1,863.40M | `$-13.35` | `$-19.09` | `$-6.61` | **9.87%** | `-13.26%` | `8/9` | `3_CANNIBAL_BUYBACKS` |
| **IIIV** | i3 Verticals, Inc. | `$19.66` | $583.87M | `$-4.04` | `$-6.13` | `$-5.60` | **9.13%** | `-13.10%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **SMPL** | Simply Good Foods Co | `$12.74` | $1,106.62M | `$-2.50` | `$-1.74` | `$-0.61` | **14.18%** | `-13.01%` | `5/9` | `2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS` |
| **CARS** | Cars.com Inc. | `$12.75` | $663.97M | `$-7.58` | `$-6.77` | `$-4.06` | **22.67%** | `-12.94%` | `6/9` | `2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS` |
| **ETSY** | ETSY INC | `$82.13` | $7,080.09M | `$-11.15` | `$-14.41` | `$-8.30` | **8.37%** | `-12.66%` | `4/9` | `3_CANNIBAL_BUYBACKS` |
| **TENB** | Tenable Holdings, Inc. | `$55.97` | $5,849.29M | `$-10.76` | `$-9.45` | `$-7.84` | **4.79%** | `-12.43%` | `7/9` | `3_CANNIBAL_BUYBACKS` |
| **RICK** | RCI HOSPITALITY HOLDINGS, IN | `$26.63` | $203.57M | `$-31.64` | `$-38.43` | `$1.42` | **17.07%** | `-12.34%` | `6/9` | `3_CANNIBAL_BUYBACKS | 4_CLUSTER_INSIDER_BUY` |
| **AN** | AUTONATION, INC. | `$180.73` | $5,780.39M | `$-30.15` | `$-268.86` | `$-12.65` | **0.40%** | `-12.31%` | `5/9` | `3_CANNIBAL_BUYBACKS | 4_CLUSTER_INSIDER_BUY` |
| **ZG** | ZILLOW GROUP, INC. | `$29.39` | $6,621.71M | `$0.54` | `$3.01` | `$5.11` | **4.73%** | `-12.07%` | `7/9` | `3_CANNIBAL_BUYBACKS` |
| **CROX** | Crocs, Inc. | `$164.62` | $7,527.26M | `$-32.80` | `$-41.73` | `$-8.13` | **10.02%** | `-11.92%` | `5/9` | `3_CANNIBAL_BUYBACKS | 4_CLUSTER_INSIDER_BUY` |
| **FCN** | FTI CONSULTING, INC | `$210.22` | $5,729.38M | `$-36.68` | `$-21.74` | `$2.62` | **6.17%** | `-11.73%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **YELP** | YELP INC | `$19.10` | $1,040.81M | `$0.43` | `$-0.31` | `$4.26` | **25.27%** | `-11.38%` | `7/9` | `2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS` |
| **HGV** | Hilton Grand Vacations Inc. | `$44.08` | $3,342.27M | `NR` | `NR` | `$-8.97` | **14.15%** | `-11.36%` | `NR/9` | `3_CANNIBAL_BUYBACKS | 4_CLUSTER_INSIDER_BUY` |
| [**PYPL**](https://bobmahalo.github.io/Single-Stock-Scan/PYPL.html) | PayPal Holdings, Inc. | `$58.05` | $48,219.71M | `$-4.77` | `$-1.91` | `$10.25` | **13.06%** | `-11.22%` | `8/9` | `2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS` |
| **UTMD** | UTAH MEDICAL PRODUCTS INC | `$70.65` | $201.32M | `$29.74` | `$33.48` | `$37.00` | **5.39%** | `-11.05%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **DVA** | DAVITA INC. | `$162.69` | $10,233.20M | `$-205.04` | `$-200.57` | `$-132.91` | **12.64%** | `-10.91%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| [**DXC**](https://bobmahalo.github.io/Single-Stock-Scan/DXC.html) | DXC Technology Co | `$15.76` | $2,450.22M | `$-13.47` | `$-25.16` | `$16.27` | **42.04%** | `-10.72%` | `6/9` | `2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS` |
| **GDDY** | GoDaddy Inc. | `$98.19` | $11,908.57M | `NR` | `NR` | `$-38.78` | **14.64%** | `-10.26%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **CVEO** | Civeo Corp | `$35.19` | $363.75M | `$-19.77` | `$-16.46` | `$6.95` | **8.12%** | `-10.23%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **DHX** | DHI GROUP, INC. | `$4.02` | $170.75M | `$-0.83` | `$-1.66` | `$-1.08` | **13.03%** | `-9.93%` | `4/9` | `2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS` |

## Bucket 4: Cluster & C-Suite Insider Buying (`Bucket_4_Cluster_Insider_Buy`)

| Ticker | Company | Price | Market Cap ($M) | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | 1Y Shares % | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **PBLS** | Parabilis Medicines, Inc. | `$39.45` | $4,875.75M | `$3.89` | `$6.09` | `$8.13` | **NR** | `6,021.17%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **MAIR** | Madison Air Solutions Corp | `$24.81` | $13,153.93M | `$-1.03` | `$-1.88` | `$-0.85` | **NR** | `NR` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **BRVE** | Braveheart Bio, Inc. | `$27.52` | $2,473.23M | `$1.34` | `$3.81` | `$5.54` | **NR** | `1,765.60%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| [**GME**](https://bobmahalo.github.io/Single-Stock-Scan/GME.html) | GameStop Corp. | `$25.20` | $12,713.42M | `$1.03` | `$1.83` | `$12.17` | **5.41%** | `12.70%` | `6/9` | `4_CLUSTER_INSIDER_BUY` |
| **SMMT** | Summit Therapeutics Inc. | `$28.34` | $22,665.31M | `$0.76` | `$0.67` | `$0.70` | **-2.32%** | `7.43%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **ROL** | ROLLINS INC | `$36.87` | $17,623.14M | `$-2.08` | `$-2.84` | `$-1.39` | **3.81%** | `-1.36%` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| **KARD** | Kardigan, Inc. | `$13.28` | $1,242.97M | `$0.71` | `$4.36` | `$5.83` | **NR** | `643.69%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **ADRX** | ADARx Pharmaceuticals, Inc. | `$15.75` | $1,751.30M | `$8.04` | `$5.07` | `$5.17` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR | 4_CLUSTER_INSIDER_BUY` |
| **DPC** | DPC Holdings PLC | `$36.57` | $5,463.30M | `$1.17` | `$1.93` | `$4.42` | **NR** | `32.56%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **SCTX** | Scribe Therapeutics, Inc. | `$16.87` | $319.48M | `$8.81` | `$6.13` | `$6.61` | **NR** | `496.86%` | `NR/9` | `1_NET_CASH_FLOOR | 4_CLUSTER_INSIDER_BUY` |
| **LFTO** | Liftoff Mobile, Inc. | `$25.22` | $4,273.38M | `$-6.03` | `$-7.45` | `$-6.47` | **NR** | `25.65%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **LILA** | Liberty Latin America Ltd. | `$9.56` | $1,861.33M | `$-43.57` | `$-46.82` | `$-13.43` | **NR** | `-6.26%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **COHR** | COHERENT CORP. | `$270.24` | $53,226.11M | `$-13.17` | `$-3.36` | `$34.94` | **-3.44%** | `25.33%` | `6/9` | `4_CLUSTER_INSIDER_BUY` |
| **ATTO** | Attovia Therapeutics, Inc. | `$17.12` | $782.83M | `$2.44` | `$8.54` | `$8.70` | **NR** | `654.04%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **LYEL** | Lyell Immunopharma, Inc. | `$15.71` | $386.24M | `$1.94` | `$4.27` | `$7.84` | **-36.24%** | `15.87%` | `2/9` | `4_CLUSTER_INSIDER_BUY` |
| [**LRN**](https://bobmahalo.github.io/Single-Stock-Scan/LRN.html) | Stride, Inc. | `$82.62` | $3,474.08M | `$2.83` | `$21.29` | `$33.67` | **14.52%** | `-4.13%` | `7/9` | `2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS | 4_CLUSTER_INSIDER_BUY` |
| **ETRA** | Electra Therapeutics, Inc. | `$10.03` | $630.55M | `$4.05` | `$6.19` | `$6.25` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR | 4_CLUSTER_INSIDER_BUY` |
| **FUN** | Six Flags Entertainment Corp | `$11.81` | $1,208.28M | `$-47.73` | `$-60.39` | `$-22.78` | **NR** | `0.82%` | `4/9` | `4_CLUSTER_INSIDER_BUY` |
| **AVO** | Mission Produce, Inc. | `$11.13` | $975.86M | `$-5.05` | `$-4.62` | `$5.65` | **-0.24%** | `24.16%` | `8/9` | `4_CLUSTER_INSIDER_BUY` |
| **AVR** | Anteris Technologies Global  | `$6.04` | $589.35M | `$2.06` | `$2.07` | `$2.33` | **-15.86%** | `136.65%` | `3/9` | `4_CLUSTER_INSIDER_BUY` |
| **ET** | Energy Transfer LP | `NR` | NR | `$-20.26` | `$-19.03` | `NR` | **NR** | `0.32%` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| [**ALMS**](https://bobmahalo.github.io/Single-Stock-Scan/ALMS.html) | ALUMIS INC. | `$4.29` | $554.67M | `$0.17` | `$2.57` | `$2.93` | **-57.86%** | `24.19%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **QTTB** | Q32 Bio Inc. | `$11.33` | $339.04M | `$9.51` | `$9.41` | `$9.61` | **NR** | `143.20%` | `3/9` | `1_NET_CASH_FLOOR | 4_CLUSTER_INSIDER_BUY` |
| **CGON** | CG Oncology, Inc. | `$85.75` | $7,659.10M | `$0.21` | `$10.66` | `$10.98` | **-2.47%** | `10.73%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **SUJA** | SUJA LIFE, INC. | `$5.54` | $131.79M | `NR` | `NR` | `NR` | **NR** | `NR` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **MSM** | MSC INDUSTRIAL DIRECT CO INC | `$118.28` | $6,606.91M | `$-8.29` | `$4.23` | `$11.31` | **3.41%** | `0.12%` | `8/9` | `4_CLUSTER_INSIDER_BUY` |
| **BLSM** | BlossomHill Therapeutics, In | `$15.96` | $507.13M | `$7.08` | `NR` | `$6.64` | **NR** | `NR` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **QNT** | Quantinuum Inc. | `$56.12` | $2,065.60M | `$51.73` | `$49.68` | `$-8.62` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR | 4_CLUSTER_INSIDER_BUY` |
| **RAPP** | Rapport Therapeutics, Inc. | `$26.21` | $1,553.72M | `$6.51` | `$6.41` | `$6.60` | **-7.80%** | `24.38%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **NTSK** | Netskope Inc | `$37.03` | $15,237.60M | `$0.52` | `$-0.64` | `$0.00` | **-0.36%** | `68.19%` | `6/9` | `4_CLUSTER_INSIDER_BUY` |
| **CV** | CapsoVision, Inc | `$6.55` | $351.14M | `NR` | `NR` | `$0.49` | **-8.34%** | `14.44%` | `3/9` | `4_CLUSTER_INSIDER_BUY` |
| **UBER** | Uber Technologies, Inc | `$65.34` | $133,427.83M | `$-4.01` | `$-11.87` | `$7.69` | **7.81%** | `-1.73%` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| **FBIN** | Fortune Brands Innovations,  | `$49.44` | $5,857.44M | `$-19.94` | `$-15.91` | `NR` | **9.47%** | `-1.38%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **AMR** | Alpha Metallurgical Resource | `$149.49` | $1,892.79M | `$25.13` | `$7.16` | `$114.49` | **NR** | `-1.52%` | `4/9` | `4_CLUSTER_INSIDER_BUY` |
| **PMTS** | CPI Card Group Inc. | `$27.80` | $323.38M | `$-21.98` | `$-17.96` | `$-6.75` | **25.15%** | `2.15%` | `4/9` | `2_HIGH_FCF_TURNAROUND | 4_CLUSTER_INSIDER_BUY` |
| **TUSK** | MAMMOTH ENERGY SERVICES, INC | `$3.23` | $155.45M | `$0.19` | `$0.62` | `$5.43` | **-91.89%** | `-0.14%` | `4/9` | `4_CLUSTER_INSIDER_BUY` |
| **ANGX** | Angel Studios, Inc. | `$4.54` | $858.69M | `$-0.18` | `$-0.90` | `NR` | **NR** | `20.76%` | `4/9` | `4_CLUSTER_INSIDER_BUY` |
| **ACDC** | ProFrac Holding Corp. | `$3.82` | $695.71M | `$-5.48` | `$-6.42` | `$0.71` | **-2.29%** | `0.69%` | `3/9` | `4_CLUSTER_INSIDER_BUY` |
| **CTEV** | Claritev Corp | `$23.35` | $398.70M | `$-276.41` | `$-280.77` | `$-256.48` | **-6.98%** | `3.32%` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| **CDNL** | Cardinal Infrastructure Grou | `$5.83` | $120.08M | `NR` | `NR` | `$1.53` | **-9.81%** | `NR` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |

## Deep Tangible Book Discount (`TBV >= 80%` of Price — `167` Non-Cash-Floor Qualifiers)

| Ticker | Company | Price | Market Cap ($M) | TBV/Price % | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **BATL** | BATTALION OIL CORP | `$0.60` | $35.99M | **469.74%** | `$-1.24` | `$-1.96` | `$2.84` | `NR` | `6/9` | `4_CLUSTER_INSIDER_BUY` |
| **SGA** | SAGA COMMUNICATIONS INC | `$4.91` | $31.16M | **449.30%** | `$2.89` | `$-0.17` | `$22.04` | `-15.49%` | `NR/9` | `nan` |
| **NIKI** | Niki BioSolutions, Inc. | `$1.80` | $5.33M | **424.13%** | `NR` | `NR` | `$7.63` | `NR` | `NR/9` | `nan` |
| **PSEC** | PROSPECT CAPITAL CORP | `$1.29` | $718.46M | **400.17%** | `NR` | `NR` | `$5.16` | `NR` | `NR/9` | `nan` |
| **TTGT** | TechTarget, Inc. | `$1.71` | $124.11M | **395.20%** | `$0.34` | `$-2.70` | `$6.74` | `6.17%` | `5/9` | `nan` |
| **AWX** | AVALON HOLDINGS CORP | `$2.80` | $10.92M | **372.65%** | `$-5.89` | `$-7.57` | `$10.43` | `17.47%` | `5/9` | `nan` |
| **MBIO** | MUSTANG BIO, INC. | `$0.27` | $1.79M | **368.69%** | `$2.12` | `$1.41` | `$0.98` | `NR` | `NR/9` | `nan` |
| **EONR** | EON Resources Inc. | `$0.28` | $15.68M | **337.85%** | `$-0.16` | `$-0.74` | `$0.95` | `NR` | `1/9` | `4_CLUSTER_INSIDER_BUY` |
| **GWAV** | Greenwave Technology Solutio | `$1.64` | $4.88M | **326.78%** | `NR` | `NR` | `$5.34` | `NR` | `3/9` | `nan` |
| **AMS** | AMERICAN SHARED HOSPITAL SER | `$0.99` | $6.61M | **321.83%** | `$0.44` | `$-1.32` | `$3.19` | `NR` | `5/9` | `nan` |
| **AMPY** | Amplify Energy Corp. | `$3.36` | $134.40M | **311.17%** | `$0.11` | `$-2.63` | `$10.46` | `NR` | `7/9` | `nan` |
| **ICMB** | Investcorp Credit Management | `$1.04` | $14.98M | **291.36%** | `NR` | `NR` | `$3.02` | `NR` | `NR/9` | `nan` |
| **REI** | RING ENERGY, INC. | `$1.01` | $263.15M | **280.96%** | `$-0.00` | `$-1.96` | `$2.84` | `NR` | `4/9` | `4_CLUSTER_INSIDER_BUY` |
| **CLW** | Clearwater Paper Corp | `$17.89` | $288.78M | **274.30%** | `$-35.73` | `$-14.60` | `$49.07` | `19.67%` | `6/9` | `4_CLUSTER_INSIDER_BUY` |
| **NUS** | NU SKIN ENTERPRISES, INC. | `$3.94` | $191.79M | **264.01%** | `$-2.14` | `$-1.26` | `$10.40` | `-13.69%` | `7/9` | `nan` |
| **TLRY** | Tilray Brands, Inc. | `$2.15` | $317.00M | **261.37%** | `$0.34` | `$0.58` | `$5.61` | `NR` | `3/9` | `4_CLUSTER_INSIDER_BUY` |
| **AFCG** | Advanced Flower Capital Inc. | `$3.31` | $74.16M | **258.32%** | `NR` | `NR` | `$8.55` | `NR` | `NR/9` | `nan` |
| **HFFG** | HF Foods Group Inc. | `$1.41` | $78.40M | **240.83%** | `NR` | `NR` | `$3.40` | `17.71%` | `4/9` | `nan` |
| **BCIC** | BCP Investment Corp | `$5.61` | $69.44M | **234.25%** | `NR` | `NR` | `$13.13` | `NR` | `NR/9` | `nan` |
| **SDOT** | Sadot Group Inc. | `$3.01` | $5.15M | **230.41%** | `NR` | `NR` | `$6.94` | `NR` | `NR/9` | `nan` |
| **CION** | CION Investment Corp | `$5.99` | $294.72M | **220.36%** | `NR` | `NR` | `$13.20` | `NR` | `NR/9` | `nan` |
| **OFS** | OFS Capital Corp | `$3.38` | $45.29M | **218.24%** | `NR` | `NR` | `$7.38` | `NR` | `NR/9` | `nan` |
| **PNNT** | PENNANTPARK INVESTMENT CORP | `$2.98` | $194.91M | **212.82%** | `NR` | `NR` | `$6.35` | `NR` | `NR/9` | `nan` |
| **SHOE** | SHOE STATION GROUP INC | `$10.85` | $294.94M | **209.49%** | `$-8.70` | `$3.67` | `$22.73` | `22.56%` | `5/9` | `2_HIGH_FCF_TURNAROUND` |
| **GTIM** | Good Times Restaurants Inc. | `$1.36` | $14.36M | **206.38%** | `NR` | `NR` | `$2.81` | `18.27%` | `NR/9` | `nan` |
| **TPVG** | TriplePoint Venture Growth B | `$4.04` | $165.00M | **206.01%** | `NR` | `NR` | `$8.32` | `NR` | `NR/9` | `nan` |
| **SCM** | Stellus Capital Investment C | `$6.09` | $171.75M | **203.39%** | `NR` | `NR` | `$12.40` | `NR` | `NR/9` | `nan` |
| **NC** | NACCO INDUSTRIES INC | `$30.43` | $229.68M | **193.92%** | `$-8.81` | `$-0.50` | `$59.00` | `NR` | `5/9` | `nan` |
| **ASIX** | AdvanSix Inc. | `$13.82` | $373.26M | **185.24%** | `$-14.37` | `$-16.92` | `$25.60` | `1.04%` | `NR/9` | `nan` |
| **CCAP** | Crescent Capital BDC, Inc. | `$9.84` | $362.56M | **180.09%** | `NR` | `NR` | `$17.72` | `NR` | `NR/9` | `nan` |
| **RVII** | Robinhood Ventures Fund II | `$13.43` | $121.76M | **172.82%** | `NR` | `NR` | `$23.21` | `NR` | `NR/9` | `nan` |
| [**GCO**](https://bobmahalo.github.io/Single-Stock-Scan/GCO.html) | GENESCO INC | `$29.45` | $318.65M | **171.91%** | `$-48.68` | `$-25.04` | `$50.63` | `23.17%` | `7/9` | `4_CLUSTER_INSIDER_BUY` |
| **CLNE** | Clean Energy Fuels Corp. | `$1.46` | $321.92M | **171.14%** | `$-0.75` | `$-0.62` | `$2.50` | `13.92%` | `4/9` | `2_HIGH_FCF_TURNAROUND | 4_CLUSTER_INSIDER_BUY` |
| **HOV** | HOVNANIAN ENTERPRISES INC | `$75.01` | $480.96M | **170.21%** | `NR` | `NR` | `$127.68` | `41.12%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **SEG** | Seaport Entertainment Group  | `$18.83` | $241.72M | **164.16%** | `NR` | `NR` | `$30.91` | `NR` | `NR/9` | `nan` |
| **HRZN** | Horizon Technology Finance C | `$3.40` | $221.13M | **163.77%** | `NR` | `NR` | `$5.56` | `NR` | `NR/9` | `nan` |
| **NCMI** | National CineMedia, Inc. | `$1.37` | $129.31M | **162.63%** | `$-0.01` | `$-3.34` | `$2.23` | `14.23%` | `5/9` | `2_HIGH_FCF_TURNAROUND` |
| **FSK** | FS KKR Capital Corp | `$11.53` | $3,136.01M | **159.41%** | `NR` | `NR` | `$18.38` | `NR` | `NR/9` | `nan` |
| **INR** | INFINITY NATURAL RESOURCES,  | `$12.54` | $243.72M | **159.27%** | `$-26.49` | `$-33.27` | `$19.97` | `NR` | `7/9` | `4_CLUSTER_INSIDER_BUY` |
| **VHI** | VALHI INC /DE/ | `$15.42` | $436.71M | **158.55%** | `$-12.64` | `$2.67` | `$24.45` | `27.16%` | `3/9` | `2_HIGH_FCF_TURNAROUND` |

---

<details markdown="1">
<summary><b>📖 Open SEC Data Lake Methodology, `68`-Column Schema Dictionary & Forensic Formulas (Click to Expand)</b></summary>

### 1. Why a Normalized SEC XBRL Data Lake?
Publicly traded U.S. operating companies file quarterly (`10-Q`) and annual (`10-K`) financial statements with the SEC using XBRL (`us-gaap` taxonomy). Because different CPA firms use different XBRL tags for identical economic concepts, raw SEC queries frequently return blank cells (`NR`). Our ingestion layer maps ranked tag hierarchies and derived accounting identities ([`xbrl_aliases.yaml`](https://bobmahalo.github.io/morning-briefing/data/xbrl_aliases.yaml)) across **`5,345` active `10-K`/`10-Q` operating companies**, computes discrete Q4 values ($\text{FY} - \text{YTD}_3$), applies 1,000x share-unit scaling guards, and exports **`68` standardized columns**.

### 2. Schema Separation: Un-Opinionated Building Blocks vs. Strategy Buckets

| Column Group | Column Names / Examples | Intended Use Case |
| :--- | :--- | :--- |
| **Identity & Classification (`Cols 1–8`)** | `Ticker`, `CIK`, `Company_Name`, `Exchange`, `SIC_Code`, `SIC_Description`, `Is_Financial_Or_REIT`, `Latest_Period_End` | Universe filtering, sector/SIC peer benchmarking, and filing freshness checks. |
| **Market Pricing & Enterprise Scale (`Cols 9–13`)** | `Share_Price`, `Google_Sheets_Live_Price_Formula`, `Shares_Outstanding_M`, `Market_Cap_M`, `Enterprise_Value_M` | Live valuation multiples and Google Sheets integration. |
| **Per-Share Liquidation Floors & Yields (`Cols 14–24`)** | `Net_Cash_Ex_Debt_Per_Share`, `Graham_NCAV_Per_Share`, `Tangible_Book_Per_Share`, `FCF_Per_Share_TTM`, `FCF_to_Price_Yield_Pct`, `EBIT_to_EV_Yield_Pct` | Downside floor anchoring and inverted yield ranking (avoids negative-denominator P/E distortion). |
| **Raw TTM Flow & Balance Sheet Totals (`Cols 25–39`)** | `Revenue_TTM_M`, `Operating_Income_TTM_M`, `Net_Income_TTM_M`, `Operating_Cash_Flow_TTM_M`, `Free_Cash_Flow_TTM_M`, `Total_Cash_M`, `Total_Debt_M`, `Total_Liabilities_M`, `Stock_Buybacks_TTM_M`, `Stock_Issued_TTM_M`, `Dividends_Paid_TTM_M` | Raw dollar building blocks ($M) so external quants can construct any custom formula without re-parsing SEC filings. |
| **Efficiency, Growth & Share Dilution (`Cols 40–50`)** | `Gross_Margin_TTM_Pct`, `Operating_Margin_TTM_Pct`, `ROIC_TTM_Pct`, `ROIC_5Y_Median_Pct`, `Current_Ratio`, `Revenue_5Y_CAGR_Pct`, `Share_Count_1Y_Change_Pct`, `Share_Count_5Y_CAGR_Pct`, `Shareholder_Yield_Pct` | Quality compounder screening, capital allocation audits, and cannibal buyback tracking. |
| **Forensic Accounting & Insider Flow (`Cols 51–60`)** | `Piotroski_F_Score`, `Altman_Z_Score`, `Altman_Zone`, `Beneish_M_Score`, `SBC_Pct_OCF_TTM`, `Insider_Open_Market_Buys_12M`, `Insider_C_Suite_Buyers_12M`, `Insider_Net_Buy_USD_12M` | Solvency verification, earnings manipulation screening, and OpenInsider Form 4 cluster tracking. |
| **Optional Strategy Sieves (`Cols 61–68`)** | `Is_Dilution_Vampire` (`487` flagged), `Bucket_1_Net_Cash_Floor` (`135`), `Bucket_2_High_FCF_Turnaround` (`123`), `Bucket_3_Cannibal_Buybacks` (`302`), `Bucket_4_Cluster_Insider_Buy` (`384`), `Buckets_Count` | Optional deep-value hunting buckets feeding our `25`-stock Stage 1 Convergence Shortlist. |

### 3. Core Mathematical & Forensic Formulas

| Metric | Exact Mathematical Formula | Institutional Interpretation |
| :--- | :--- | :--- |
| **Net Cash (Ex-Debt) / Share** | $$\frac{\text{Cash \& ST Investments} - \text{Total Debt}}{N_{\text{diluted}}}$$ | Hard net cash cushion per share after extinguishing 100% of funded debt. |
| **Graham NCAV / Share** | $$\frac{\text{Current Assets} - \text{Total Liabilities} - \text{Preferred Stock}}{N_{\text{diluted}}}$$ | Benjamin Graham Net-Net liquidation floor (strict arbitrage requires $P \le 0.67 \times \text{NCAV}$). |
| **Tangible Book Value (TBV) / Share** | $$\frac{\text{Stockholders' Equity} - \text{Goodwill} - \text{Intangibles}}{N_{\text{diluted}}}$$ | Physical net worth per share stripping out M&A accounting goodwill. |
| **Altman Z-Score (5-Factor)** | $$Z = 1.2 X_1 + 1.4 X_2 + 3.3 X_3 + 0.6 X_4 + 0.999 X_5$$ | Solvency index across Operating Universe (`> 2.99` Safe, `1.81–2.99` Grey, `< 1.81` Distress). |
| **Period-Locked Flows & CapEx Guard** | $\text{FCF}_t = \text{OCF}_t - \text{CapEx}_t \le \text{OCF}_t$ (same column `TTM` or `FY`) | Zero stale-FY backfill onto active TTM rows; fails closed (`FCF = NR`) on missing or negative same-period CapEx. |
| **Bucket 1 vs. Deep TBV Split** | `Bucket_1`: Net Cash `>= 50%` (`NCAV > 0`) or NCAV `>= 50%`; Deep TBV (`>= 80%`) tracked separately | Keeps leveraged asset discounts out of liquid cash floors while surfacing `167` Deep TBV names separately. |
| **Step A Dilution Quarantine** | (`FCF < 0` & `1Y Shares > +15%` or `Stock_Issued >= 10% MCap` or `< 4Q` runway) or (`OCF < 0` & `Beneish M > -1.78`) | Quarantines `487` chronic equity diluters (`Is_Dilution_Vampire = True`). |

</details>
