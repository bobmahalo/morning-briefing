# 🗄️ Open SEC XBRL Data Lake & Wide-Net Market Scanner
**Generated:** 2026-11-29 22:42 UTC | **Coverage:** `5,344` Active `10-K`/`10-Q` Operating Companies (`68` Normalized Columns) | **Quotes:** `2026-11-29 22:35:08 UTC` (`Fresh`)

[☕ Daily Morning Briefing](https://bobmahalo.github.io/morning-briefing/) | [⚡ TL;DR](https://bobmahalo.github.io/morning-briefing/TLDR.html) | [📈 $100K Model Portfolio](https://bobmahalo.github.io/morning-briefing/PORTFOLIO.html) | [🎯 Tactical Dip Radar](https://bobmahalo.github.io/morning-briefing/TACTICAL_DIP.html) | [🗂️ Single Stock Directory](https://bobmahalo.github.io/Single-Stock-Scan/)  
[🎓 Master Curriculum](https://bobmahalo.github.io/morning-briefing/CURRICULUM.html) | [🔬 SSR Executive Curriculum](https://bobmahalo.github.io/morning-briefing/SSR_CURRICULUM.html) | [📘 Tactical Dip Curriculum](https://bobmahalo.github.io/morning-briefing/TACTICAL_CURRICULUM.html) | [🗄️ Open SEC Data Lake](https://bobmahalo.github.io/morning-briefing/DATA_LAKE.html)

> **🏛️ True Stock Ownership & Custody Education:** Holding shares in broker "Street Name" means you only hold a beneficial entitlement while Cede & Co. holds legal title. Learn how Direct Registration (DRS) protects your shares from broker insolvency and short-lending at **[WhyDRS.org](https://www.whydrs.org)** ([Advocacy](https://www.whydrs.org/advocacy) | [Free Resources](https://www.whydrs.org/free-resources)).

> **Disclaimer:** *This report and open dataset are for educational and informational purposes only and do not constitute financial advice. The author is not a licensed financial advisor. All investments carry risk, and you should conduct your own due diligence before making any financial decisions.*

## 1. Centralized SEC XBRL Data Lake (Direct Download & Query Endpoints)

Instead of burning paid API tokens querying slow-moving quarterly balance sheets one ticker at a time, this repository compiles the SEC EDGAR nightly bulk archives (`companyfacts.zip` + `submissions.zip`, `~2.8 GB` raw XBRL) through a deterministic CPA tag-fallback normalizer into a compact **`~2.6 MB`** dataset covering **`5,344` `10-K`/`10-Q` companies** across **`68` columns**. `SIC 6000–6799` Financials & REITs are retained in the master table (`Is_Financial_Or_REIT = True`) while excluded from operating Hunting Buckets and Stage 1 (alongside stale or deregistered/regime-shifted filers) and surfaced separately in `Financial_REIT_Signals.csv` (`219` pinned signals). Updated every weekend.

| Dataset Artifact | Scope & Row Count | Format | Direct Download / Query Link | Raw GitHub Endpoint (For Scripts & Bots) |
| :--- | :--- | :---: | :---: | :---: |
| **Master Universe (All Scanned Filers)** | `5,344` rows × `68` cols | `CSV` | [📥 Download CSV](https://bobmahalo.github.io/morning-briefing/data/Master_Universe_All_Stocks.csv) | [`raw/.../Master_Universe_All_Stocks.csv`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/Master_Universe_All_Stocks.csv) |
| **Master Universe SQLite Database** | `5,344` rows (`master_universe` table) | `SQLite3` | [📥 Download SQLite](https://bobmahalo.github.io/morning-briefing/data/master_universe.sqlite) | [`raw/.../master_universe.sqlite`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/master_universe.sqlite) |
| **Non-Dilutive Operating Hunting Buckets** | `957` fresh operating rows (`>= 1` bucket, non-Fin/REIT) | `CSV` | [📥 Download CSV](https://bobmahalo.github.io/morning-briefing/data/Hunting_Buckets_Sub5_and_DeepValue.csv) | [`raw/.../Hunting_Buckets_Sub5_and_DeepValue.csv`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/Hunting_Buckets_Sub5_and_DeepValue.csv) |
| **Stage 1 Forensic Convergence Shortlist** | `18` fresh operating multi-bucket survivors | `CSV` | [📥 Download CSV](https://bobmahalo.github.io/morning-briefing/data/Stage1_Convergence_Shortlist.csv) | [`raw/.../Stage1_Convergence_Shortlist.csv`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/Stage1_Convergence_Shortlist.csv) |
| **Financials & REITs Pinned Signals** | `219` fresh `SIC 6000–6799` buyback/insider signals | `CSV` | [📥 Download CSV](https://bobmahalo.github.io/morning-briefing/data/Financial_REIT_Signals.csv) | [`raw/.../Financial_REIT_Signals.csv`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/Financial_REIT_Signals.csv) |
| **CPA XBRL Tag Fallback Dictionary** | Ranked `us-gaap` aliases & derived identities | `YAML` | [📥 View YAML](https://bobmahalo.github.io/morning-briefing/data/xbrl_aliases.yaml) | [`raw/.../xbrl_aliases.yaml`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/xbrl_aliases.yaml) |

<details markdown="1">
<summary>⚡ <b>Quick-Start Code Snippets: Query All `5,344` Stocks in 1 Line (Python, SQLite, Google Sheets — Zero API Tokens)</b></summary>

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
> Every weekend, the bulk scanner rebuilds all `5,344` rows from scratch out of the SEC EDGAR bulk archives. If a contributor manually edits a CSV, the next weekend refresh will overwrite it—and manual CSV edits cannot be audited for lookahead bias or unit errors.

| Contribution Type | Where It Lives in the Pipeline | How to Propose an Upgrade | Community Benefit |
| :--- | :--- | :--- | :--- |
| **1. Missing CPA XBRL Tag Fallback** | [`xbrl_aliases.yaml`](https://bobmahalo.github.io/morning-briefing/data/xbrl_aliases.yaml) | Identify a ticker where a standard GAAP line item shows `NR` due to an unusual CPA taxonomy tag and submit the `us-gaap:TagName` rank order. | Eliminates blank cells across all filers using that accounting convention. |
| **2. New Un-Opinionated Fundamental Column** | `models/wide_net_scoreboard.py` | Propose a deterministic accounting ratio or balance-sheet metric built from SEC `10-K`/`10-Q` line items (e.g., Interest Coverage, Cash Conversion Cycle, Gross Profitability). | Once verified by `pytest`, our weekend engine compiles and hosts your column across all `5,344` stocks automatically every week. |
| **3. Custom Strategy Sieve / Factor Idea** | Community Discussion / PR | Use Columns `1–60` (pure fundamentals & forensics) to test your own risk-tolerance rules, then share high-signal mathematical sieves for review. | Shared alpha discovery without duplicating `2.8 GB` SEC data pulls. |

</details>

---

## 2. Wide-Net Market Scanner: Universe Health & 4 Hunting Buckets

- **Total Operating `10-K`/`10-Q` Companies Scanned:** `5,344` (`4,698` non-dilutive operating filers + `646` quarantined by Step A Dilution Sieve)
- **Companies with Live Exchange Price:** `4,368` (`1,174` trading at `<= $5.00/sh`)
- **Stage 1 Multi-Bucket Forensic Survivors:** `18` companies passing all binary solvency, dilution, and F-Score gates

### Summary of the 4 Hunting Buckets

| Hunting Bucket | Total Qualifiers | Sub-$5.00 (`<= $5`) | `$5.01 - $20.00` | `> $20.00` |
| :--- | ---: | ---: | ---: | ---: |
| **1. Net Cash Floor / Graham Net-Net (`Bucket_1_Net_Cash_Floor`)** | **402** | `196` | `145` | `61` |
| **2. High-FCF Deep Value Turnaround (`Bucket_2_High_FCF_Turnaround`)** | **143** | `37` | `50` | `56` |
| **3. Cannibal Share Buybacks (`Bucket_3_Cannibal_Buybacks`)** | **310** | `10` | `48` | `252` |
| **4. C-Suite / Cluster Insider Buying (`Bucket_4_Cluster_Insider_Buy`)** | **345** | `134` | `89` | `112` |

## Bucket 1: Net Cash Floor & Graham Net-Nets (`Bucket_1_Net_Cash_Floor`)

| Ticker | Company | Price | Market Cap ($M) | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | 1Y Shares % | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **MBIO** | MUSTANG BIO, INC. | `$0.26` | $1.72M | `$2.12` | `$1.41` | `$0.98` | **NR** | `7.92%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **WETH** | Wetouch Technology Inc. | `$0.80` | $35.68M | `$3.81` | `$3.97` | `$4.32` | **19.81%** | `272.29%` | `5/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND` |
| **CDT** | CDT Equity Inc. | `$0.22` | $0.42M | `$0.90` | `$-9.44` | `$71.78` | **NR** | `16.62%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **MSAI** | MultiSensor AI Holdings, Inc | `$2.46` | $5.46M | `$9.15` | `$10.17` | `$12.05` | **NR** | `-95.78%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **OPAL** | OPAL Fuels Inc. | `$0.66` | $19.56M | `$2.45` | `$-11.57` | `$-0.54` | **-95.17%** | `4.82%` | `NR/9` | `1_NET_CASH_FLOOR | 4_CLUSTER_INSIDER_BUY` |
| **APVO** | Aptevo Therapeutics Inc. | `$0.34` | $1.18M | `$1.24` | `$0.06` | `$1.11` | **NR** | `-79.44%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **CTNT** | CHEETAH NET SUPPLY CHAIN SER | `$1.35` | $3.61M | `$4.83` | `$32.40` | `$32.67` | **NR** | `66.91%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **REVB** | REVELATION BIOSCIENCES, INC. | `$3.53` | $2.41M | `$12.17` | `$9.48` | `$10.58` | **NR** | `-88.46%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **AIFA** | All In FutureTech Alliance,  | `$2.88` | $18.49M | `$8.75` | `$3.08` | `$4.26` | **-53.56%** | `-83.11%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **PLRX** | PLIANT THERAPEUTICS, INC. | `$0.63` | $39.18M | `$1.83` | `$1.63` | `$2.04` | **-170.45%** | `0.88%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **PHUN** | Phunware, Inc. | `$1.48` | $30.60M | `$4.17` | `$3.94` | `$3.96` | **NR** | `2.42%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **SRXH** | SRX Global Inc. | `$0.71` | $14.47M | `$1.89` | `$3.10` | `$3.11` | **NR** | `3,258.64%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **CLYD** | Clywedog Therapeutics Holdin | `$4.31` | $15.59M | `$10.86` | `$9.14` | `$10.62` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR` |
| **PEW** | GrabAGun Digital Holdings In | `$1.30` | $38.47M | `$3.25` | `$2.84` | `$3.38` | **-47.56%** | `-1.41%` | `4/9` | `1_NET_CASH_FLOOR` |
| **XPON** | Expion Energy, Inc. | `$1.92` | $1.94M | `$4.54` | `$0.73` | `$6.01` | **NR** | `-89.52%` | `5/9` | `1_NET_CASH_FLOOR` |
| **XLO** | Xilio Therapeutics, Inc. | `$7.75` | $54.75M | `$16.45` | `$8.48` | `$9.66` | **-105.26%** | `-86.54%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **GDC** | GD Culture Group Ltd | `$0.74` | $3.08M | `$1.50` | `$8.61` | `$117.21` | **NR** | `-75.22%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **BCYC** | BICYCLE THERAPEUTICS PLC | `$3.23` | $226.04M | `$6.52` | `$6.80` | `$7.22` | **-78.32%** | `0.98%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **EROC** | ERock, Inc. | `$5.58` | $268.57M | `$10.61` | `$2.11` | `NR` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR` |
| **MSN** | EMERSON RADIO CORP | `$0.26` | $5.37M | `$0.48` | `$0.72` | `$0.74` | **-69.22%** | `0.00%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **MRLN** | Merlin, Inc. | `$0.82` | $84.50M | `$1.54` | `$1.21` | `$-0.25` | **NR** | `45.22%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **FBIO** | Fortress Biotech, Inc. | `$2.20` | $74.24M | `$4.11` | `$3.18` | `$4.74` | **NR** | `1.95%` | `4/9` | `1_NET_CASH_FLOOR | 4_CLUSTER_INSIDER_BUY` |
| **SCYX** | SCYNEXIS INC | `$2.56` | $25.48M | `$4.56` | `$4.16` | `$5.93` | **NR** | `-76.28%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **INVE** | INVE Technologies, Inc. | `$2.02` | $48.32M | `$3.60` | `$3.38` | `$5.49` | **NR** | `0.44%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **IMA** | ImageneBio, Inc. | `$3.94` | $49.08M | `$6.71` | `$9.33` | `$10.29` | **NR** | `11.40%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **QNT** | Quantinuum Inc. | `$32.49` | $1,195.86M | `$51.73` | `$51.99` | `$-8.62` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR | 4_CLUSTER_INSIDER_BUY` |
| **TVRD** | Tvardi Therapeutics, Inc. | `$1.06` | $14.17M | `$1.65` | `$1.13` | `$1.14` | **NR** | `42.45%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **KAPA** | Kairos Pharma, LTD. | `$0.43` | $2.04M | `$0.67` | `$0.61` | `$0.81` | **NR** | `-77.50%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **MYPS** | PLAYSTUDIOS, Inc. | `$4.95` | $59.62M | `$7.59` | `$6.29` | `$8.07` | **34.01%** | `-4.18%` | `NR/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS` |
| **LABT** | Lakewood-Amedex Biotherapeut | `$0.24` | $2.19M | `$0.36` | `$0.32` | `$0.33` | **NR** | `243.62%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **IVDA** | Iveda Solutions, Inc. | `$0.17` | $2.29M | `$0.25` | `$0.34` | `$0.36` | **NR** | `127.32%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **JAGU** | Jaguar Uranium Corp. | `$0.62` | $12.56M | `$0.89` | `$0.80` | `$1.20` | **NR** | `123.53%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **RNA** | Atrium Therapeutics, Inc. | `$7.60` | $163.94M | `$10.73` | `$9.23` | `$9.50` | **-37.91%** | `-0.40%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **JANX** | Janux Therapeutics, Inc. | `$11.14` | $681.58M | `$15.12` | `$14.50` | `$14.90` | **-7.95%** | `1.72%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **GTBP** | GT Biopharma, Inc. | `$3.45` | $7.37M | `$4.64` | `$3.65` | `$3.65` | **NR** | `-79.91%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **NNDM** | Nano Dimension Ltd. | `$1.18` | $233.91M | `$1.56` | `$1.98` | `$2.78` | **NR** | `-4.32%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **AIDX** | 20/20 Biolabs, Inc. | `$0.17` | $2.41M | `$0.22` | `$0.08` | `$0.03` | **NR** | `167.19%` | `5/9` | `1_NET_CASH_FLOOR` |
| **SCNX** | Scienture Holdings, Inc. | `$2.02` | $3.60M | `$2.56` | `$-10.97` | `$-6.08` | **NR** | `-95.60%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **JTAI** | Jet.AI Inc. | `$0.63` | $2.24M | `$0.77` | `$-0.12` | `$7.33` | **NR** | `-8.80%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **VTGN** | Vistagen Therapeutics, Inc. | `$0.18` | $8.40M | `$0.22` | `$0.30` | `$0.32` | **NR** | `16.94%` | `NR/9` | `1_NET_CASH_FLOOR` |

## Bucket 2: High-FCF Deep Value Turnarounds (`Bucket_2_High_FCF_Turnaround`)

| Ticker | Company | Price | Market Cap ($M) | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | 1Y Shares % | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **SNDK** | Sandisk Corp | `$73.61` | $10,473.92M | `$34.68` | `$54.07` | `$92.34` | **165.79%** | `-2.91%` | `NR/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND` |
| **PAAI** | Paradium.AI, Inc. | `$0.57` | $27.12M | `$-1.88` | `$-1.79` | `$-1.14` | **144.72%** | `0.31%` | `NR/9` | `2_HIGH_FCF_TURNAROUND` |
| **AMS** | AMERICAN SHARED HOSPITAL SER | `$0.97` | $6.48M | `$0.44` | `$-1.32` | `$3.19` | **106.73%** | `2.02%` | `NR/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND` |
| **FLUX** | Flux Power Holdings, Inc. | `$0.22` | $4.81M | `$-0.07` | `$-0.17` | `$-0.05` | **103.20%** | `2.92%` | `NR/9` | `2_HIGH_FCF_TURNAROUND` |
| **MKTW** | MARKETWISE, INC. | `$19.35` | $56.79M | `$7.34` | `$-124.76` | `$-23.43` | **91.75%** | `12.97%` | `NR/9` | `2_HIGH_FCF_TURNAROUND` |
| **XRX** | Xerox Holdings Corp | `$0.72` | $96.20M | `$-0.54` | `$-40.97` | `$-20.89` | **79.00%** | `4.04%` | `NR/9` | `2_HIGH_FCF_TURNAROUND` |
| **CMTL** | COMTECH TELECOMMUNICATIONS C | `$1.00` | $30.14M | `$0.74` | `$-6.36` | `$-4.55` | **73.62%** | `1.50%` | `5/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND` |
| [**CRMD**](https://bobmahalo.github.io/Single-Stock-Scan/CRMD.html) | CorMedix Inc. | `$5.69` | $452.57M | `$4.42` | `$0.59` | `$1.05` | **68.02%** | `0.95%` | `6/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND | 4_CLUSTER_INSIDER_BUY` |
| **EBS** | Emergent BioSolutions Inc. | `$5.43` | $279.44M | `$-6.57` | `$-2.41` | `$1.18` | **67.42%** | `-2.10%` | `7/9` | `2_HIGH_FCF_TURNAROUND` |
| **KODK** | EASTMAN KODAK CO | `$8.16` | $796.09M | `$2.04` | `$-0.18` | `$6.41` | **58.41%** | `20.97%` | `NR/9` | `2_HIGH_FCF_TURNAROUND` |
| [**CRWS**](https://bobmahalo.github.io/Single-Stock-Scan/CRWS.html) | CROWN CRAFTS INC | `$2.35` | $25.55M | `$-1.25` | `$2.00` | `$3.26` | **54.92%** | `1.58%` | `NR/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND` |
| **TTEC** | TTEC Holdings, Inc. | `$2.97` | $146.67M | `$0.42` | `$-13.71` | `NR` | **53.60%** | `1.72%` | `NR/9` | `2_HIGH_FCF_TURNAROUND` |
| **PLTK** | Playtika Holding Corp. | `$2.38` | $910.77M | `$-5.00` | `$-7.61` | `$-6.27` | **52.85%** | `1.76%` | `NR/9` | `2_HIGH_FCF_TURNAROUND` |
| **CTVA** | Corteva, Inc. | `$8.23` | $5,495.40M | `$-3.23` | `$-0.86` | `$9.34` | **51.22%** | `-1.24%` | `7/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND | 4_CLUSTER_INSIDER_BUY` |
| **PAGP** | PLAINS GP HOLDINGS LP | `$25.48` | $5,047.62M | `$3.34` | `$3.02` | `NR` | **44.99%** | `0.11%` | `5/9` | `2_HIGH_FCF_TURNAROUND` |
| [**DXC**](https://bobmahalo.github.io/Single-Stock-Scan/DXC.html) | DXC Technology Co | `$14.96` | $2,325.06M | `$-13.47` | `$-25.16` | `$16.27` | **44.30%** | `-10.72%` | `6/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS` |
| **COLL** | COLLEGIUM PHARMACEUTICAL, IN | `$25.00` | $776.89M | `$4.48` | `$-38.22` | `$-33.21` | **43.29%** | `-1.69%` | `NR/9` | `2_HIGH_FCF_TURNAROUND` |
| [**DLTH**](https://bobmahalo.github.io/Single-Stock-Scan/DLTH.html) | DULUTH HOLDINGS INC. | `$3.89` | $141.52M | `$-1.71` | `$-0.99` | `$4.88` | **40.66%** | `4.98%` | `7/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND` |
| **SSTK** | Shutterstock, Inc. | `$2.16` | $80.11M | `$-0.63` | `$-11.46` | `$-0.68` | **38.23%** | `4.43%` | `NR/9` | `2_HIGH_FCF_TURNAROUND` |
| **PBF** | PBF Energy Inc. | `$56.32` | $6,913.64M | `$-0.95` | `$-8.95` | `$64.81` | **37.97%** | `4.07%` | `NR/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND` |
| **SENEA** | Seneca Foods Corp | `$35.27` | $241.14M | `$-0.87` | `$46.62` | `$117.32` | **37.80%** | `-1.61%` | `NR/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND` |
| **DK** | Delek US Holdings, Inc. | `$52.85` | $3,203.76M | `$-34.77` | `$-41.51` | `NR` | **37.50%** | `0.94%` | `NR/9` | `2_HIGH_FCF_TURNAROUND` |
| **PARR** | PAR PACIFIC HOLDINGS, INC. | `$59.58` | $2,983.59M | `$-2.48` | `$5.56` | `$43.80` | **34.42%** | `-0.43%` | `NR/9` | `2_HIGH_FCF_TURNAROUND` |
| **MYPS** | PLAYSTUDIOS, Inc. | `$4.95` | $59.62M | `$7.59` | `$6.29` | `$8.07` | **34.01%** | `-4.18%` | `NR/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS` |
| [**UFI**](https://bobmahalo.github.io/Single-Stock-Scan/UFI.html) | UNIFI INC | `$5.53` | $102.80M | `$-3.81` | `$3.31` | `NR` | **34.01%** | `1.24%` | `6/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND` |
| **VSNT** | Versant Media Group, Inc. | `$35.31` | $4,891.78M | `$-12.72` | `$-10.94` | `$-0.65` | **33.53%** | `-3.91%` | `NR/9` | `2_HIGH_FCF_TURNAROUND` |
| **TBLA** | Taboola.com Ltd. | `$1.97` | $563.03M | `$-0.09` | `$-0.13` | `$1.31` | **31.07%** | `-6.50%` | `NR/9` | `2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS` |
| **LCUT** | LIFETIME BRANDS, INC | `$7.27` | $167.10M | `$-4.42` | `$9.99` | `$3.49` | **30.36%** | `1.45%` | `NR/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND` |
| **MSGM** | Motorsport Games Inc. | `$3.36` | $18.03M | `$0.96` | `$0.47` | `$0.34` | **29.15%** | `-1.67%` | `NR/9` | `2_HIGH_FCF_TURNAROUND | 4_CLUSTER_INSIDER_BUY` |
| **PMTS** | CPI Card Group Inc. | `$24.47` | $284.64M | `$-21.98` | `$-17.96` | `$-6.75` | **28.58%** | `2.15%` | `NR/9` | `2_HIGH_FCF_TURNAROUND | 4_CLUSTER_INSIDER_BUY` |
| **IMXI** | International Money Express, | `$5.56` | $168.02M | `$0.63` | `$1.08` | `$3.18` | **28.37%** | `1.69%` | `NR/9` | `2_HIGH_FCF_TURNAROUND` |
| **DSP** | Viant Technology Inc. | `$11.23` | $238.33M | `$7.64` | `$7.99` | `$3.88` | **28.22%** | `10.66%` | `NR/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND` |
| [**NRDS**](https://bobmahalo.github.io/Single-Stock-Scan/NRDS.html) | NERDWALLET, INC. | `$8.02` | $518.89M | `$1.03` | `$2.01` | `$3.11` | **28.14%** | `-15.86%` | `NR/9` | `2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS` |
| **IMMR** | IMMERSION CORP | `$6.55` | $217.50M | `$4.17` | `$5.82` | `$6.92` | **28.11%** | `2.11%` | `NR/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND` |
| **MBLY** | Mobileye Global Inc. | `$4.49` | $1,133.29M | `$5.09` | `$5.76` | `$9.19` | **27.97%** | `16.85%` | `NR/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND | 4_CLUSTER_INSIDER_BUY` |
| **JVA** | COFFEE HOLDING CO INC | `$5.03` | $28.71M | `$0.17` | `$4.29` | `$5.43` | **27.78%** | `0.00%` | `NR/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND` |
| **VHI** | VALHI INC /DE/ | `$15.13` | $428.50M | `$6.97` | `$30.15` | `$24.45` | **27.68%** | `0.07%` | `NR/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND` |
| **IPM** | INTELLIGENT PROTECTION MANAG | `$1.73` | $15.63M | `$0.71` | `$-0.11` | `$0.47` | **27.39%** | `-0.55%` | `5/9` | `2_HIGH_FCF_TURNAROUND | 4_CLUSTER_INSIDER_BUY` |
| **HBB** | Hamilton Beach Brands Holdin | `$29.63` | $398.70M | `$3.90` | `$10.43` | `$15.88` | **26.89%** | `-0.38%` | `5/9` | `2_HIGH_FCF_TURNAROUND` |
| **ADT** | ADT Inc. | `$9.89` | $7,228.61M | `$-8.77` | `$-15.53` | `$-8.38` | **26.66%** | `NR` | `7/9` | `2_HIGH_FCF_TURNAROUND` |

## Bucket 3: Cannibal Buybacks (`Bucket_3_Cannibal_Buybacks`)

| Ticker | Company | Price | Market Cap ($M) | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | 1Y Shares % | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **AMCX** | AMC Global Media Inc. | `$8.94` | $373.90M | `$-31.01` | `$-35.26` | `$12.86` | **25.70%** | `-25.64%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **BTMD** | biote Corp. | `$0.96` | $26.27M | `$-4.23` | `$-4.29` | `$-2.72` | **28.20%** | `-25.32%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **IBTA** | Ibotta, Inc. | `$53.83` | $1,256.88M | `$5.34` | `$5.21` | `$10.21` | **6.48%** | `-20.52%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **FOUR** | Shift4 Payments, Inc. | `$43.58` | $3,266.06M | `$-48.68` | `$-67.53` | `$-17.16` | **19.11%** | `-20.08%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **PAYC** | Paycom Software, Inc. | `$241.64` | $10,882.21M | `$-13.98` | `$-21.99` | `$13.95` | **6.06%** | `-19.97%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **YEXT** | Yext, Inc. | `$7.52` | $744.32M | `$-1.36` | `$-2.52` | `$-0.76` | **7.12%** | `-19.68%` | `NR/9` | `3_CANNIBAL_BUYBACKS | 4_CLUSTER_INSIDER_BUY` |
| **PRKS** | United Parks & Resorts Inc. | `$39.23` | $1,782.50M | `$-51.76` | `$-64.88` | `$-13.19` | **8.43%** | `-16.71%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **ZD** | ZIFF DAVIS, INC. | `$50.47` | $1,670.67M | `$20.04` | `$8.40` | `$18.25` | **6.49%** | `-16.21%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **PINS** | PINTEREST, INC. | `$19.68` | $11,466.59M | `$-1.00` | `$1.18` | `$4.37` | **11.01%** | `-16.11%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| [**NRDS**](https://bobmahalo.github.io/Single-Stock-Scan/NRDS.html) | NERDWALLET, INC. | `$8.02` | $518.89M | `$1.03` | `$2.01` | `$3.11` | **28.14%** | `-15.86%` | `NR/9` | `2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS` |
| **PD** | PagerDuty, Inc. | `$15.10` | $1,187.61M | `$-2.28` | `$-1.68` | `$1.03` | **10.66%** | `-15.65%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **BFAM** | BRIGHT HORIZONS FAMILY SOLUT | `$52.91` | $2,536.03M | `$-35.42` | `$-50.00` | `$-22.54` | **9.99%** | `-15.25%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **DBX** | DROPBOX, INC. | `$37.41` | $8,420.99M | `$0.16` | `$-16.59` | `$-11.89` | **10.87%** | `-15.09%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **DIN** | Dine Brands Global, Inc. | `$36.52` | $449.02M | `$-126.16` | `$-143.12` | `$-86.47` | **11.89%** | `-14.76%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **PGNY** | Progyny, Inc. | `$36.27` | $2,671.19M | `$1.24` | `$2.75` | `$5.35` | **6.72%** | `-14.57%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| [**HOG**](https://bobmahalo.github.io/Single-Stock-Scan/HOG.html) | HARLEY-DAVIDSON, INC. | `$35.25` | $3,559.98M | `$-3.41` | `$2.82` | `$29.39` | **8.76%** | `-14.52%` | `8/9` | `1_NET_CASH_FLOOR | 3_CANNIBAL_BUYBACKS | 4_CLUSTER_INSIDER_BUY` |
| **CHTR** | CHARTER COMMUNICATIONS, INC. | `$147.27` | $17,222.41M | `$-905.82` | `$-987.46` | `$-160.46` | **22.81%** | `-14.26%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **BILL** | BILL Holdings, Inc. | `$61.54` | $5,285.24M | `$-6.14` | `$6.49` | `$8.80` | **7.83%** | `-14.25%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **CRM** | Salesforce, Inc. | `$197.18` | $162,275.02M | `$-40.62` | `$-59.73` | `$-32.82` | **9.34%** | `-13.55%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **MIDD** | MIDDLEBY Corp | `$135.26` | $5,891.32M | `$-39.36` | `$-26.32` | `$-18.52` | **6.32%** | `-13.53%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **CPRI** | Capri Holdings Ltd | `$17.98` | $1,857.71M | `$-13.17` | `$-19.09` | `$-6.61` | **9.90%** | `-13.26%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **IIIV** | i3 Verticals, Inc. | `$20.13` | $597.98M | `$-0.05` | `$-6.13` | `$-5.60` | **8.91%** | `-13.10%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **SMPL** | Simply Good Foods Co | `$12.22` | $1,061.45M | `$-2.50` | `$-1.74` | `$-0.61` | **14.79%** | `-13.01%` | `NR/9` | `2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS` |
| **CARS** | Cars.com Inc. | `$12.69` | $660.84M | `$-7.58` | `$-6.77` | `$-4.06` | **22.78%** | `-12.94%` | `NR/9` | `2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS` |
| **ETSY** | ETSY INC | `$78.86` | $6,798.63M | `$23.50` | `$-14.41` | `$-8.30` | **8.71%** | `-12.66%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **TENB** | Tenable Holdings, Inc. | `$45.70` | $4,776.00M | `$-3.31` | `$-9.45` | `$-7.84` | **5.87%** | `-12.43%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **AN** | AUTONATION, INC. | `$182.61` | $5,840.52M | `$-12.80` | `$-44.16` | `$-12.65` | **0.39%** | `-12.31%` | `5/9` | `3_CANNIBAL_BUYBACKS | 4_CLUSTER_INSIDER_BUY` |
| **ZG** | ZILLOW GROUP, INC. | `$30.66` | $6,907.85M | `$2.28` | `$3.01` | `$5.11` | **4.53%** | `-12.07%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **CROX** | Crocs, Inc. | `$154.67` | $7,072.29M | `$-32.80` | `$-41.73` | `$-8.13` | **10.66%** | `-11.92%` | `NR/9` | `3_CANNIBAL_BUYBACKS | 4_CLUSTER_INSIDER_BUY` |
| **FCN** | FTI CONSULTING, INC | `$212.26` | $5,784.97M | `$-36.68` | `$-21.74` | `$2.62` | **6.11%** | `-11.73%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **YELP** | YELP INC | `$19.22` | $1,047.35M | `$1.80` | `$-0.31` | `$4.26` | **25.11%** | `-11.38%` | `NR/9` | `2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS` |
| **HGV** | Hilton Grand Vacations Inc. | `$44.55` | $3,377.90M | `NR` | `NR` | `$-8.97` | **14.00%** | `-11.36%` | `NR/9` | `3_CANNIBAL_BUYBACKS | 4_CLUSTER_INSIDER_BUY` |
| [**PYPL**](https://bobmahalo.github.io/Single-Stock-Scan/PYPL.html) | PayPal Holdings, Inc. | `$59.00` | $49,008.84M | `$-4.77` | `$-1.91` | `$10.25` | **12.85%** | `-11.22%` | `8/9` | `2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS` |
| **UTMD** | UTAH MEDICAL PRODUCTS INC | `$72.88` | $207.67M | `$29.80` | `$33.48` | `$37.00` | **5.23%** | `-11.05%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **DVA** | DAVITA INC. | `$162.72` | $10,235.40M | `$-33.83` | `$-200.57` | `$-132.91` | **12.64%** | `-10.91%` | `7/9` | `2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS` |
| [**DXC**](https://bobmahalo.github.io/Single-Stock-Scan/DXC.html) | DXC Technology Co | `$14.96` | $2,325.06M | `$-13.47` | `$-25.16` | `$16.27` | **44.30%** | `-10.72%` | `6/9` | `1_NET_CASH_FLOOR | 2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS` |
| [**ZUMZ**](https://bobmahalo.github.io/Single-Stock-Scan/ZUMZ.html) | Zumiez Inc | `$14.51` | $222.45M | `$-11.54` | `$-3.40` | `$16.20` | **11.27%** | `-10.63%` | `8/9` | `1_NET_CASH_FLOOR | 3_CANNIBAL_BUYBACKS` |
| **GDDY** | GoDaddy Inc. | `$105.20` | $12,758.10M | `NR` | `NR` | `$-38.78` | **13.67%** | `-10.26%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **CVEO** | Civeo Corp | `$32.28` | $333.67M | `$-19.77` | `$-16.46` | `$6.95` | **8.85%** | `-10.23%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **DHX** | DHI GROUP, INC. | `$3.62` | $153.55M | `$-0.83` | `$-1.66` | `$-1.08` | **14.49%** | `-9.93%` | `4/9` | `2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS` |

## Bucket 4: Cluster & C-Suite Insider Buying (`Bucket_4_Cluster_Insider_Buy`)

| Ticker | Company | Price | Market Cap ($M) | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | 1Y Shares % | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **PBLS** | Parabilis Medicines, Inc. | `$32.68` | $4,039.02M | `$3.89` | `$6.09` | `$8.13` | **NR** | `6,021.17%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **MAIR** | Madison Air Solutions Corp | `$23.40` | $12,406.37M | `$4.73` | `$-1.88` | `$-0.85` | **NR** | `NR` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **BRVE** | Braveheart Bio, Inc. | `$23.51` | $2,112.85M | `$1.34` | `$3.81` | `$5.54` | **NR** | `1,765.60%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| [**GME**](https://bobmahalo.github.io/Single-Stock-Scan/GME.html) | GameStop Corp. | `$26.71` | $13,475.22M | `$1.03` | `$1.83` | `$12.17` | **5.11%** | `12.70%` | `6/9` | `4_CLUSTER_INSIDER_BUY` |
| **SMMT** | Summit Therapeutics Inc. | `$10.59` | $8,469.50M | `$0.76` | `$0.67` | `$0.70` | **-6.22%** | `7.43%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **ROL** | ROLLINS INC | `$38.44` | $18,373.67M | `$-0.56` | `$-2.84` | `$-1.39` | **3.66%** | `-1.36%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **KARD** | Kardigan, Inc. | `$13.39` | $1,253.27M | `$0.71` | `$4.36` | `$5.83` | **NR** | `643.69%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **ADRX** | ADARx Pharmaceuticals, Inc. | `$13.77` | $1,531.13M | `$8.04` | `$5.07` | `$5.17` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR | 4_CLUSTER_INSIDER_BUY` |
| **DPC** | DPC Holdings PLC | `$33.21` | $4,961.34M | `$1.37` | `$1.93` | `$4.42` | **NR** | `32.56%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **SCTX** | Scribe Therapeutics, Inc. | `$12.49` | $236.53M | `$8.81` | `$6.13` | `$6.61` | **NR** | `496.86%` | `NR/9` | `1_NET_CASH_FLOOR | 4_CLUSTER_INSIDER_BUY` |
| **LFTO** | Liftoff Mobile, Inc. | `$23.79` | $4,031.08M | `$-5.92` | `$-7.45` | `$-6.47` | **NR** | `25.65%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **LILA** | Liberty Latin America Ltd. | `$9.41` | $1,832.13M | `$-0.25` | `$-46.82` | `$-13.43` | **NR** | `-6.26%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **ATTO** | Attovia Therapeutics, Inc. | `$15.92` | $727.74M | `$2.44` | `$8.54` | `$8.70` | **NR** | `654.04%` | `NR/9` | `1_NET_CASH_FLOOR | 4_CLUSTER_INSIDER_BUY` |
| **LYEL** | Lyell Immunopharma, Inc. | `$15.48` | $380.58M | `$1.94` | `$4.27` | `$7.84` | **-36.78%** | `15.87%` | `2/9` | `4_CLUSTER_INSIDER_BUY` |
| **ETRA** | Electra Therapeutics, Inc. | `$8.65` | $543.80M | `$4.05` | `$6.19` | `$6.25` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR | 4_CLUSTER_INSIDER_BUY` |
| **AVO** | Mission Produce, Inc. | `$10.87` | $953.06M | `$-4.88` | `$-4.62` | `$5.65` | **-0.24%** | `24.16%` | `8/9` | `4_CLUSTER_INSIDER_BUY` |
| [**ALMS**](https://bobmahalo.github.io/Single-Stock-Scan/ALMS.html) | ALUMIS INC. | `$4.54` | $586.35M | `$0.17` | `$2.57` | `$2.93` | **-54.73%** | `24.19%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **AVR** | Anteris Technologies Global  | `$5.89` | $574.24M | `$2.06` | `$2.07` | `$2.33` | **-16.28%** | `136.65%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| [**LRN**](https://bobmahalo.github.io/Single-Stock-Scan/LRN.html) | Stride, Inc. | `$80.04` | $3,365.59M | `$2.83` | `$21.29` | `$33.67` | **14.99%** | `-4.13%` | `7/9` | `2_HIGH_FCF_TURNAROUND | 3_CANNIBAL_BUYBACKS | 4_CLUSTER_INSIDER_BUY` |
| **FUN** | Six Flags Entertainment Corp | `$11.10` | $1,135.64M | `$-47.59` | `$-53.15` | `$-22.78` | **NR** | `0.82%` | `4/9` | `4_CLUSTER_INSIDER_BUY` |
| **QTTB** | Q32 Bio Inc. | `$9.42` | $281.88M | `$9.51` | `$9.41` | `$9.61` | **-11.90%** | `143.20%` | `3/9` | `4_CLUSTER_INSIDER_BUY` |
| **SUJA** | SUJA LIFE, INC. | `$4.85` | $115.38M | `NR` | `NR` | `NR` | **NR** | `NR` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **MSM** | MSC INDUSTRIAL DIRECT CO INC | `$107.00` | $5,976.83M | `$-2.61` | `$4.23` | `$11.31` | **3.77%** | `0.12%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **CGON** | CG Oncology, Inc. | `$84.71` | $7,566.21M | `$0.21` | `$10.66` | `$10.98` | **-2.50%** | `10.73%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **BLSM** | BlossomHill Therapeutics, In | `$14.58` | $463.42M | `$7.08` | `NR` | `$6.64` | **NR** | `NR` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **QNT** | Quantinuum Inc. | `$32.49` | $1,195.86M | `$51.73` | `$51.99` | `$-8.62` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR | 4_CLUSTER_INSIDER_BUY` |
| **RAPP** | Rapport Therapeutics, Inc. | `$25.32` | $1,500.96M | `$6.51` | `$6.41` | `$6.60` | **-8.07%** | `24.38%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **NTSK** | Netskope Inc | `$26.44` | $10,709.41M | `$0.46` | `$-0.42` | `$0.19` | **-0.65%** | `274.71%` | `6/9` | `4_CLUSTER_INSIDER_BUY` |
| **ET** | Energy Transfer LP | `NR` | NR | `$-20.26` | `$-19.03` | `NR` | **NR** | `0.32%` | `4/9` | `4_CLUSTER_INSIDER_BUY` |
| **CV** | CapsoVision, Inc | `$5.81` | $311.47M | `NR` | `NR` | `$0.49` | **-9.40%** | `14.44%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **UBER** | Uber Technologies, Inc | `$66.35` | $135,479.94M | `$-4.01` | `$-11.87` | `$7.69` | **7.69%** | `-1.73%` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| **FBIN** | Fortune Brands Innovations,  | `$49.81` | $5,901.86M | `$-19.94` | `$-15.91` | `NR` | **9.40%** | `-1.38%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **AMR** | Alpha Metallurgical Resource | `$140.45` | $1,778.38M | `$24.91` | `$7.16` | `$114.49` | **1.00%** | `-1.52%` | `4/9` | `1_NET_CASH_FLOOR | 4_CLUSTER_INSIDER_BUY` |
| **PMTS** | CPI Card Group Inc. | `$24.47` | $284.64M | `$-21.98` | `$-17.96` | `$-6.75` | **28.58%** | `2.15%` | `NR/9` | `2_HIGH_FCF_TURNAROUND | 4_CLUSTER_INSIDER_BUY` |
| **TUSK** | MAMMOTH ENERGY SERVICES, INC | `$2.91` | $140.05M | `$0.19` | `$0.62` | `$5.43` | **-102.00%** | `-0.14%` | `4/9` | `4_CLUSTER_INSIDER_BUY` |
| **ANGX** | Angel Studios, Inc. | `$4.10` | $776.32M | `$0.22` | `$-0.90` | `NR` | **NR** | `20.76%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **ACDC** | ProFrac Holding Corp. | `$3.10` | $564.58M | `$-5.48` | `$-6.42` | `$0.71` | **-2.82%** | `0.69%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **CDNL** | Cardinal Infrastructure Grou | `$6.29` | $129.56M | `NR` | `NR` | `$1.53` | **-9.09%** | `NR` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **BSX** | BOSTON SCIENTIFIC CORP | `$45.13` | $65,414.73M | `$-0.67` | `$1.51` | `$0.02` | **5.09%** | `-2.22%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **GLOO** | Gloo Holdings, Inc. | `$2.37` | $199.31M | `$-0.01` | `$-0.52` | `$-0.24` | **-33.26%** | `923.44%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |

---

<details markdown="1">
<summary><b>📖 Open SEC Data Lake Methodology, `68`-Column Schema Dictionary & Forensic Formulas (Click to Expand)</b></summary>

### 1. Why a Normalized SEC XBRL Data Lake?
Publicly traded U.S. operating companies file quarterly (`10-Q`) and annual (`10-K`) financial statements with the SEC using XBRL (`us-gaap` taxonomy). Because different CPA firms use different XBRL tags for identical economic concepts, raw SEC queries frequently return blank cells (`NR`). Our ingestion layer maps ranked tag hierarchies and derived accounting identities ([`xbrl_aliases.yaml`](https://bobmahalo.github.io/morning-briefing/data/xbrl_aliases.yaml)) across **`5,344` active `10-K`/`10-Q` operating companies**, computes discrete Q4 values ($\text{FY} - \text{YTD}_3$), applies 1,000x share-unit scaling guards, and exports **`68` standardized columns**.

### 2. Schema Separation: Un-Opinionated Building Blocks vs. Strategy Buckets

| Column Group | Column Names / Examples | Intended Use Case |
| :--- | :--- | :--- |
| **Identity & Classification (`Cols 1–8`)** | `Ticker`, `CIK`, `Company_Name`, `Exchange`, `SIC_Code`, `SIC_Description`, `Is_Financial_Or_REIT`, `Latest_Period_End` | Universe filtering, sector/SIC peer benchmarking, and filing freshness checks. |
| **Market Pricing & Enterprise Scale (`Cols 9–13`)** | `Share_Price`, `Google_Sheets_Live_Price_Formula`, `Shares_Outstanding_M`, `Market_Cap_M`, `Enterprise_Value_M` | Live valuation multiples and Google Sheets integration. |
| **Per-Share Liquidation Floors & Yields (`Cols 14–24`)** | `Net_Cash_Ex_Debt_Per_Share`, `Graham_NCAV_Per_Share`, `Tangible_Book_Per_Share`, `FCF_Per_Share_TTM`, `FCF_to_Price_Yield_Pct`, `EBIT_to_EV_Yield_Pct` | Downside floor anchoring and inverted yield ranking (avoids negative-denominator P/E distortion). |
| **Raw TTM Flow & Balance Sheet Totals (`Cols 25–39`)** | `Revenue_TTM_M`, `Operating_Income_TTM_M`, `Net_Income_TTM_M`, `Operating_Cash_Flow_TTM_M`, `Free_Cash_Flow_TTM_M`, `Total_Cash_M`, `Total_Debt_M`, `Total_Liabilities_M`, `Stock_Buybacks_TTM_M`, `Stock_Issued_TTM_M`, `Dividends_Paid_TTM_M` | Raw dollar building blocks ($M) so external quants can construct any custom formula without re-parsing SEC filings. |
| **Efficiency, Growth & Share Dilution (`Cols 40–50`)** | `Gross_Margin_TTM_Pct`, `Operating_Margin_TTM_Pct`, `ROIC_TTM_Pct`, `ROIC_5Y_Median_Pct`, `Current_Ratio`, `Revenue_5Y_CAGR_Pct`, `Share_Count_1Y_Change_Pct`, `Share_Count_5Y_CAGR_Pct`, `Shareholder_Yield_Pct` | Quality compounder screening, capital allocation audits, and cannibal buyback tracking. |
| **Forensic Accounting & Insider Flow (`Cols 51–60`)** | `Piotroski_F_Score`, `Altman_Z_Score`, `Altman_Zone`, `Beneish_M_Score`, `SBC_Pct_OCF_TTM`, `Insider_Open_Market_Buys_12M`, `Insider_C_Suite_Buyers_12M`, `Insider_Net_Buy_USD_12M` | Solvency verification, earnings manipulation screening, and OpenInsider Form 4 cluster tracking. |
| **Optional Strategy Sieves (`Cols 61–68`)** | `Is_Dilution_Vampire` (`646` flagged), `Bucket_1_Net_Cash_Floor` (`402`), `Bucket_2_High_FCF_Turnaround` (`143`), `Bucket_3_Cannibal_Buybacks` (`310`), `Bucket_4_Cluster_Insider_Buy` (`345`), `Buckets_Count` | Optional deep-value hunting buckets feeding our `18`-stock Stage 1 Convergence Shortlist. |

### 3. Core Mathematical & Forensic Formulas

| Metric | Exact Mathematical Formula | Institutional Interpretation |
| :--- | :--- | :--- |
| **Net Cash (Ex-Debt) / Share** | $$\frac{\text{Cash \& ST Investments} - \text{Total Debt}}{N_{\text{diluted}}}$$ | Hard net cash cushion per share after extinguishing 100% of funded debt. |
| **Graham NCAV / Share** | $$\frac{\text{Current Assets} - \text{Total Liabilities} - \text{Preferred Stock}}{N_{\text{diluted}}}$$ | Benjamin Graham Net-Net liquidation floor (strict arbitrage requires $P \le 0.67 \times \text{NCAV}$). |
| **Tangible Book Value (TBV) / Share** | $$\frac{\text{Stockholders' Equity} - \text{Goodwill} - \text{Intangibles}}{N_{\text{diluted}}}$$ | Physical net worth per share stripping out M&A accounting goodwill. |
| **Altman Z-Score (5-Factor)** | $$Z = 1.2 X_1 + 1.4 X_2 + 3.3 X_3 + 0.6 X_4 + 0.999 X_5$$ | Solvency index across Operating Universe (`> 2.99` Safe, `1.81–2.99` Grey, `< 1.81` Distress). |
| **Step A Dilution Quarantine** | `Share_Count_1Y_Change_Pct > 10%` or (`FCF < 0` & `Stock_Issued > 5% MCap`) | Quarantines `{vampires:,}` chronic equity diluters (`Is_Dilution_Vampire = True`). |

</details>
