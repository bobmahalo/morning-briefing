# 🗄️ Open SEC XBRL Data Lake & Wide-Net Market Scanner
**Generated:** 2026-12-15 13:40 UTC | **Coverage:** `5,349` Active `10-K`/`10-Q` SEC Filers (`3,922` Operating + `1,427` Fin/REIT · `68` Normalized Columns) | **Quotes:** `2026-12-13 21:03:12 UTC` (`Fresh`)

[☕ Daily Morning Briefing](https://bobmahalo.github.io/morning-briefing/) | [⚡ TL;DR](https://bobmahalo.github.io/morning-briefing/TLDR.html) | [📈 $100K Model Portfolio](https://bobmahalo.github.io/morning-briefing/PORTFOLIO.html) | [🎯 Tactical Dip Radar](https://bobmahalo.github.io/morning-briefing/TACTICAL_DIP.html) | [🗂️ Single Stock Directory](https://bobmahalo.github.io/Single-Stock-Scan/)  
[🎓 Master Curriculum](https://bobmahalo.github.io/morning-briefing/CURRICULUM.html) | [🔬 SSR Executive Curriculum](https://bobmahalo.github.io/morning-briefing/SSR_CURRICULUM.html) | [📘 Tactical Dip Curriculum](https://bobmahalo.github.io/morning-briefing/TACTICAL_CURRICULUM.html) | [🗄️ Open SEC Data Lake](https://bobmahalo.github.io/morning-briefing/DATA_LAKE.html)

> **🏛️ True Stock Ownership & Custody Education:** Holding shares in broker "Street Name" means you only hold a beneficial entitlement while Cede & Co. holds legal title. Learn how Direct Registration (DRS) protects your shares from broker insolvency and short-lending at **[WhyDRS.org](https://www.whydrs.org)** ([Advocacy](https://www.whydrs.org/advocacy) | [Free Resources](https://www.whydrs.org/free-resources)).

> **Disclaimer:** *This report and open dataset are for educational and informational purposes only and do not constitute financial advice. The author is not a licensed financial advisor. All investments carry risk, and you should conduct your own due diligence before making any financial decisions.*

## 1. Centralized SEC XBRL Data Lake (Direct Download & Query Endpoints)

Instead of burning paid API tokens querying slow-moving quarterly balance sheets one ticker at a time, this repository compiles the SEC EDGAR nightly bulk archives (`companyfacts.zip` + `submissions.zip`, `~2.8 GB` raw XBRL) through a deterministic CPA tag-fallback normalizer into a compact **`~2.6 MB`** dataset covering **`5,349` `10-K`/`10-Q` companies** across **`68` columns**. `SIC 6000–6799` Financials & REITs are retained in the master table (`Is_Financial_Or_REIT = True`) while excluded from operating Hunting Buckets and Stage 1 (alongside stale or deregistered/regime-shifted filers) and surfaced separately in `Financial_REIT_Signals.csv` (`245` pinned signals). Updated every weekend.

| Dataset Artifact | Scope & Row Count | Format | Direct Download / Query Link | Raw GitHub Endpoint (For Scripts & Bots) |
| :--- | :--- | :---: | :---: | :---: |
| **Master Universe (All Scanned Filers)** | `5,349` rows × `68` cols | `CSV` | [📥 Download CSV](https://bobmahalo.github.io/morning-briefing/data/Master_Universe_All_Stocks.csv) | [`raw/.../Master_Universe_All_Stocks.csv`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/Master_Universe_All_Stocks.csv) |
| **Master Universe SQLite Database** | `5,349` rows (`master_universe` table) | `SQLite3` | [📥 Download SQLite](https://bobmahalo.github.io/morning-briefing/data/master_universe.sqlite) | [`raw/.../master_universe.sqlite`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/master_universe.sqlite) |
| **Non-Dilutive Operating Hunting Buckets** | `787` fresh operating rows (`>= 1` bucket, non-Fin/REIT) | `CSV` | [📥 Download CSV](https://bobmahalo.github.io/morning-briefing/data/Hunting_Buckets_Sub5_and_DeepValue.csv) | [`raw/.../Hunting_Buckets_Sub5_and_DeepValue.csv`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/Hunting_Buckets_Sub5_and_DeepValue.csv) |
| **Stage 1 Forensic Convergence Shortlist** | `24` fresh operating multi-bucket survivors | `CSV` | [📥 Download CSV](https://bobmahalo.github.io/morning-briefing/data/Stage1_Convergence_Shortlist.csv) | [`raw/.../Stage1_Convergence_Shortlist.csv`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/Stage1_Convergence_Shortlist.csv) |
| **Financials & REITs Pinned Signals** | `245` fresh `SIC 6000–6799` buyback/insider signals | `CSV` | [📥 Download CSV](https://bobmahalo.github.io/morning-briefing/data/Financial_REIT_Signals.csv) | [`raw/.../Financial_REIT_Signals.csv`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/Financial_REIT_Signals.csv) |
| **CPA XBRL Tag Fallback Dictionary** | Ranked `us-gaap` aliases & derived identities | `YAML` | [📥 View YAML](https://bobmahalo.github.io/morning-briefing/data/xbrl_aliases.yaml) | [`raw/.../xbrl_aliases.yaml`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/xbrl_aliases.yaml) |

<details markdown="1">
<summary>⚡ <b>Quick-Start Code Snippets: Query All `5,349` Stocks in 1 Line (Python, SQLite, Google Sheets — Zero API Tokens)</b></summary>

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
> Every weekend, the bulk scanner rebuilds all `5,349` rows from scratch out of the SEC EDGAR bulk archives. If a contributor manually edits a CSV, the next weekend refresh will overwrite it—and manual CSV edits cannot be audited for lookahead bias or unit errors.

| Contribution Type | Where It Lives in the Pipeline | How to Propose an Upgrade | Community Benefit |
| :--- | :--- | :--- | :--- |
| **1. Missing CPA XBRL Tag Fallback** | [`xbrl_aliases.yaml`](https://bobmahalo.github.io/morning-briefing/data/xbrl_aliases.yaml) | Identify a ticker where a standard GAAP line item shows `NR` due to an unusual CPA taxonomy tag and submit the `us-gaap:TagName` rank order. | Eliminates blank cells across all filers using that accounting convention. |
| **2. New Un-Opinionated Fundamental Column** | `models/wide_net_scoreboard.py` | Propose a deterministic accounting ratio or balance-sheet metric built from SEC `10-K`/`10-Q` line items (e.g., Interest Coverage, Cash Conversion Cycle, Gross Profitability). | Once verified by `pytest`, our weekend engine compiles and hosts your column across all `5,349` stocks automatically every week. |
| **3. Custom Strategy Sieve / Factor Idea** | Community Discussion / PR | Use Columns `1–60` (pure fundamentals & forensics) to test your own risk-tolerance rules, then share high-signal mathematical sieves for review. | Shared alpha discovery without duplicating `2.8 GB` SEC data pulls. |

</details>

---

## 2. Wide-Net Market Scanner: Universe Health & 4 Hunting Buckets

- **Total SEC `10-K`/`10-Q` Filers Scanned:** `5,349` (`3,922` Operating + `1,427` `SIC 6000–6799` Fin/REIT) — Operating breakdown: `3,461` non-dilutive + `461` quarantined by Step A Dilution Sieve (`487` total flagged across full lake)
- **Companies with Live Exchange Price:** `4,329` (`1,169` trading at `<= $5.00/sh`)
- **Stage 1 Multi-Bucket Forensic Survivors:** `24` companies passing all binary solvency, dilution, and F-Score gates

### Summary of the 4 Hunting Buckets

| Hunting Bucket | Total Qualifiers | Sub-$5.00 (`<= $5`) | `$5.01 - $20.00` | `> $20.00` |
| :--- | ---: | ---: | ---: | ---: |
| **1. Net Cash Floor / Graham NCAV (`Bucket_1_Net_Cash_Floor`)** | **152** | `88` | `53` | `11` |
| **2. High-FCF Deep Value Turnaround (`Bucket_2_High_FCF_Turnaround`)** | **121** | `31` | `40` | `50` |
| **3. Cannibal Share Buybacks (`Bucket_3_Cannibal_Buybacks`)** | **302** | `10` | `45` | `247` |
| **4. C-Suite / Cluster Insider Buying (`Bucket_4_Cluster_Insider_Buy`)** | **393** | `153` | `111` | `117` |
| **Supplemental: Deep Tangible Book Discount (`TBV >= 80%`, Ex-Bucket 1)** | **176** | `44` | `79` | `53` |

## Bucket 1: Net Cash Floor & Graham NCAV (`Bucket_1_Net_Cash_Floor`)

| Ticker | Company | Price | Market Cap ($M) | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | 1Y Shares % | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **ENSC** | Ensysce Biosciences, Inc. | `$0.31` | $6.03M | `$1.52` | `$1.39` | `$1.41` | **NR** | `449.43%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **MSAI** | MultiSensor AI Holdings, Inc | `$2.06` | $4.58M | `$9.15` | `$10.17` | `$12.05` | **NR** | `-95.78%` | `3/9` | `1_NET_CASH_FLOOR` |
| **CTNT** | CHEETAH NET SUPPLY CHAIN SER | `$1.39` | $3.71M | `$4.83` | `$32.40` | `$32.67` | **NR** | `66.91%` | `4/9` | `1_NET_CASH_FLOOR` |
| **KLRS** | Kalaris Therapeutics, Inc. | `$1.00` | $23.80M | `$3.42` | `$1.83` | `$1.99` | **NR** | `27.28%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **PLRX** | PLIANT THERAPEUTICS, INC. | `$0.60` | $37.00M | `$1.83` | `$1.63` | `$2.04` | **-180.50%** | `0.88%` | `2/9` | `1_NET_CASH_FLOOR` |
| **PHUN** | Phunware, Inc. | `$1.40` | $28.84M | `$4.17` | `$3.94` | `$3.96` | **NR** | `2.42%` | `2/9` | `1_NET_CASH_FLOOR` |
| **SGLY** | Singularity Future Technolog | `$3.07` | $17.19M | `$8.73` | `$8.02` | `$8.22` | **NR** | `-23.22%` | `1/9` | `1_NET_CASH_FLOOR` |
| **SRXH** | SRX Global Inc. | `$0.69` | $14.04M | `$1.89` | `$3.10` | `$3.11` | **NR** | `3,258.64%` | `2/9` | `1_NET_CASH_FLOOR` |
| **PEW** | GrabAGun Digital Holdings In | `$1.29` | $38.17M | `$2.99` | `$2.84` | `$3.38` | **-47.93%** | `-1.41%` | `3/9` | `1_NET_CASH_FLOOR` |
| **XLO** | Xilio Therapeutics, Inc. | `$7.38` | $52.13M | `$16.45` | `$8.48` | `$9.66` | **-110.54%** | `-86.54%` | `5/9` | `1_NET_CASH_FLOOR` |
| **IMA** | ImageneBio, Inc. | `$3.08` | $38.30M | `$6.71` | `$9.33` | `$10.29` | **NR** | `11.40%` | `3/9` | `1_NET_CASH_FLOOR` |
| **MRLN** | Merlin, Inc. | `$0.72` | $74.28M | `$1.54` | `$1.21` | `$-0.25` | **NR** | `45.22%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **BCYC** | BICYCLE THERAPEUTICS PLC | `$3.04` | $213.09M | `$6.52` | `$6.80` | `$7.22` | **-83.08%** | `0.98%` | `1/9` | `1_NET_CASH_FLOOR` |
| **AIFA** | All In FutureTech Alliance,  | `$2.90` | $18.62M | `$6.15` | `$3.08` | `$4.26` | **NR** | `-83.11%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **FBIO** | Fortress Biotech, Inc. | `$1.76` | $59.56M | `$3.58` | `$3.18` | `$4.74` | **NR** | `1.95%` | `4/9` | `1_NET_CASH_FLOOR · 4_CLUSTER_INSIDER_BUY` |
| **ZEO** | Zeo Energy Corp. | `$0.22` | $1.19M | `$0.41` | `$1.65` | `$-0.98` | **58.17%** | `NR` | `4/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **CLYD** | Clywedog Therapeutics Holdin | `$6.00` | $21.71M | `$10.86` | `$9.14` | `$10.62` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR` |
| **SCYX** | SCYNEXIS INC | `$2.54` | $25.28M | `$4.56` | `$4.16` | `$5.93` | **NR** | `-76.28%` | `4/9` | `1_NET_CASH_FLOOR` |
| **INVE** | INVE Technologies, Inc. | `$2.13` | $50.82M | `$3.60` | `$3.38` | `$5.49` | **NR** | `0.44%` | `3/9` | `1_NET_CASH_FLOOR` |
| **EROC** | ERock, Inc. | `$6.49` | $312.41M | `$10.61` | `$2.11` | `NR` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR` |
| **NNDM** | Nano Dimension Ltd. | `$0.99` | $195.28M | `$1.56` | `$1.98` | `$2.78` | **NR** | `-4.32%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **RNA** | Atrium Therapeutics, Inc. | `$6.87` | $148.20M | `$10.73` | `$9.23` | `$9.50` | **-41.94%** | `-0.40%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **JAGU** | Jaguar Uranium Corp. | `$0.58` | $11.69M | `$0.88` | `$0.80` | `$1.20` | **NR** | `123.53%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **JANX** | Janux Therapeutics, Inc. | `$10.18` | $622.85M | `$15.12` | `$14.50` | `$14.90` | **-8.70%** | `1.72%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **NNE** | Nano Nuclear Energy Inc. | `$7.01` | $378.41M | `$10.38` | `$10.35` | `$11.00` | **NR** | `36.84%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **MYPS** | PLAYSTUDIOS, Inc. | `$5.38` | $64.80M | `$7.59` | `$6.29` | `$8.07` | **31.29%** | `-4.18%` | `5/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **MED** | MEDIFAST INC | `$10.20` | $114.06M | `$13.58` | `$12.74` | `$16.12` | **-3.39%** | `1.74%` | `4/9` | `1_NET_CASH_FLOOR` |
| **ALDX** | Aldeyra Therapeutics, Inc. | `$0.96` | $57.80M | `$1.15` | `$0.58` | `$0.58` | **NR** | `0.32%` | `NR/9` | `1_NET_CASH_FLOOR · 4_CLUSTER_INSIDER_BUY` |
| **YARW** | Yarrow Bioscience, Inc. | `$15.09` | $229.90M | `$17.97` | `$17.55` | `$17.56` | **NR** | `-8.58%` | `1/9` | `1_NET_CASH_FLOOR` |
| **NB** | NIOCORP DEVELOPMENTS LTD | `$2.31` | $338.35M | `$2.75` | `$2.59` | `$2.93` | **NR** | `22.71%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **MBLY** | Mobileye Global Inc. | `$4.28` | $1,080.29M | `$5.09` | `$5.76` | `$9.19` | **29.34%** | `16.85%` | `5/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND · 4_CLUSTER_INSIDER_BUY` |
| **ELOX** | Eloxx Pharmaceuticals, Inc. | `$12.62` | $51.57M | `$13.77` | `$10.05` | `$10.05` | **NR** | `1,787.34%` | `2/9` | `1_NET_CASH_FLOOR` |
| **AMWL** | American Well Corp | `$10.10` | $172.30M | `$10.48` | `$9.69` | `$9.20` | **-11.22%** | `5.21%` | `5/9` | `1_NET_CASH_FLOOR` |
| **LGL** | LGL GROUP INC | `$6.67` | $84.17M | `$6.89` | `$6.86` | `$6.81` | **NR** | `128.02%` | `4/9` | `1_NET_CASH_FLOOR` |
| **CABR** | Caring Brands, Inc. | `$0.65` | $7.48M | `$0.66` | `$0.68` | `$0.46` | **NR** | `-16.26%` | `NR/9` | `1_NET_CASH_FLOOR` |
| [**KROS**](https://bobmahalo.github.io/Single-Stock-Scan/KROS.html) | Keros Therapeutics, Inc. | `$12.28` | $240.99M | `$12.45` | `$13.22` | `$14.22` | **-20.03%** | `-35.59%` | `6/9` | `1_NET_CASH_FLOOR` |
| **QNT** | Quantinuum Inc. | `$51.71` | $1,903.38M | `$51.73` | `$49.68` | `$-8.62` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR · 4_CLUSTER_INSIDER_BUY` |
| **AVTX** | Avalo Therapeutics, Inc. | `$6.95` | $401.87M | `$6.79` | `$6.15` | `$7.37` | **NR** | `218.87%` | `2/9` | `1_NET_CASH_FLOOR` |
| [**KULR**](https://bobmahalo.github.io/Single-Stock-Scan/KULR.html) | KULR Technology Group, Inc. | `$1.19` | $55.07M | `$1.12` | `$1.34` | `$1.68` | **NR** | `1.33%` | `2/9` | `1_NET_CASH_FLOOR` |
| **QTTB** | Q32 Bio Inc. | `$10.26` | $307.02M | `$9.51` | `$9.41` | `$9.61` | **NR** | `143.20%` | `3/9` | `1_NET_CASH_FLOOR` |

## Bucket 2: High-FCF Deep Value Turnarounds (`Bucket_2_High_FCF_Turnaround`)

| Ticker | Company | Price | Market Cap ($M) | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | 1Y Shares % | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| [**SNDK**](https://bobmahalo.github.io/Single-Stock-Scan/SNDK.html) | Sandisk Corp | `$85.51` | $12,167.16M | `$34.68` | `$54.07` | `$92.34` | **142.72%** | `-2.91%` | `7/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **FLUX** | Flux Power Holdings, Inc. | `$0.22` | $4.73M | `$-0.36` | `$-0.17` | `$-0.05` | **105.02%** | `2.92%` | `3/9` | `2_HIGH_FCF_TURNAROUND` |
| **MKTW** | MARKETWISE, INC. | `$19.75` | $57.97M | `$7.34` | `$-124.76` | `$-23.43` | **89.89%** | `12.97%` | `3/9` | `2_HIGH_FCF_TURNAROUND` |
| **EBS** | Emergent BioSolutions Inc. | `$5.00` | $257.33M | `$-6.57` | `$-2.41` | `$1.18` | **73.21%** | `-2.10%` | `7/9` | `2_HIGH_FCF_TURNAROUND` |
| [**CRMD**](https://bobmahalo.github.io/Single-Stock-Scan/CRMD.html) | CorMedix Inc. | `$5.31` | $422.34M | `$4.42` | `$0.59` | `$1.05` | **72.89%** | `0.95%` | `6/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND · 4_CLUSTER_INSIDER_BUY` |
| **PLTK** | Playtika Holding Corp. | `$2.00` | $765.35M | `$-5.03` | `$-7.61` | `$-6.27` | **62.89%** | `1.76%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| [**DLTH**](https://bobmahalo.github.io/Single-Stock-Scan/DLTH.html) | DULUTH HOLDINGS INC. | `$2.99` | $105.74M | `$-1.72` | `$-1.15` | `$4.83` | **60.40%** | `2.46%` | `7/9` | `2_HIGH_FCF_TURNAROUND` |
| **KODK** | EASTMAN KODAK CO | `$8.10` | $789.75M | `$2.02` | `$-0.18` | `$6.41` | **58.88%** | `20.97%` | `6/9` | `2_HIGH_FCF_TURNAROUND` |
| **ZEO** | Zeo Energy Corp. | `$0.22` | $1.19M | `$0.41` | `$1.65` | `$-0.98` | **58.17%** | `NR` | `4/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| [**CRWS**](https://bobmahalo.github.io/Single-Stock-Scan/CRWS.html) | CROWN CRAFTS INC | `$2.25` | $24.46M | `$-1.25` | `$2.00` | `$3.26` | **57.36%** | `1.58%` | `NR/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| [**DXC**](https://bobmahalo.github.io/Single-Stock-Scan/DXC.html) | DXC Technology Co | `$14.58` | $2,266.76M | `$-13.47` | `$-25.16` | `$16.27` | **45.44%** | `-10.72%` | `6/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **COLL** | COLLEGIUM PHARMACEUTICAL, IN | `$24.07` | $747.99M | `$-5.16` | `$-38.22` | `$-33.21` | **44.96%** | `-1.69%` | `5/9` | `2_HIGH_FCF_TURNAROUND` |
| **SENEA** | Seneca Foods Corp | `$34.92` | $238.75M | `$-4.54` | `$46.62` | `$117.32` | **38.17%** | `-1.61%` | `NR/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| [**UFI**](https://bobmahalo.github.io/Single-Stock-Scan/UFI.html) | UNIFI INC | `$5.22` | $97.03M | `$-3.81` | `$3.31` | `NR` | **36.03%** | `1.24%` | `6/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **PBF** | PBF Energy Inc. | `$59.55` | $7,309.53M | `$-1.12` | `$-8.95` | `$64.81` | **35.91%** | `4.07%` | `3/9` | `2_HIGH_FCF_TURNAROUND` |
| **DK** | Delek US Holdings, Inc. | `$56.09` | $3,399.54M | `$-34.91` | `$-54.27` | `NR` | **35.34%** | `0.94%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| **LCUT** | LIFETIME BRANDS, INC | `$6.62` | $152.27M | `$-8.33` | `$-1.23` | `$3.49` | **33.32%** | `1.45%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| **PARR** | PAR PACIFIC HOLDINGS, INC. | `$63.80` | $3,195.16M | `$-2.51` | `$5.56` | `$43.80` | **32.14%** | `-0.43%` | `6/9` | `2_HIGH_FCF_TURNAROUND` |
| **TBLA** | Taboola.com Ltd. | `$1.91` | $544.45M | `$-0.09` | `$-0.34` | `$1.31` | **32.13%** | `-6.50%` | `5/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **GDRX** | GoodRx Holdings, Inc. | `$1.95` | $682.61M | `$-0.46` | `$-0.10` | `$0.75` | **31.98%** | `0.65%` | `6/9` | `2_HIGH_FCF_TURNAROUND` |
| **IMXI** | International Money Express, | `$4.93` | $149.13M | `$0.63` | `$0.45` | `$3.18` | **31.96%** | `1.69%` | `NR/9` | `2_HIGH_FCF_TURNAROUND` |
| **VSNT** | Versant Media Group, Inc. | `$37.72` | $5,224.96M | `$-13.53` | `$-14.55` | `$-0.65` | **31.39%** | `-3.91%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| **MYPS** | PLAYSTUDIOS, Inc. | `$5.38` | $64.80M | `$7.59` | `$6.29` | `$8.07` | **31.29%** | `-4.18%` | `5/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **JVA** | COFFEE HOLDING CO INC | `$4.72` | $26.94M | `$-0.21` | `$4.29` | `$5.43` | **29.61%** | `0.00%` | `2/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| [**M**](https://bobmahalo.github.io/Single-Stock-Scan/M.html) | Macy's, Inc. | `$18.41` | $4,770.84M | `$-16.73` | `$-16.93` | `$13.76` | **29.51%** | `-2.53%` | `7/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **MBLY** | Mobileye Global Inc. | `$4.28` | $1,080.29M | `$5.09` | `$5.76` | `$9.19` | **29.34%** | `16.85%` | `5/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND · 4_CLUSTER_INSIDER_BUY` |
| [**NRDS**](https://bobmahalo.github.io/Single-Stock-Scan/NRDS.html) | NERDWALLET, INC. | `$7.70` | $498.19M | `$1.03` | `$2.01` | `$3.11` | **29.31%** | `-15.86%` | `8/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **DSP** | Viant Technology Inc. | `$11.26` | $238.97M | `$7.64` | `$7.99` | `$3.88` | **28.15%** | `10.66%` | `7/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **HBB** | Hamilton Beach Brands Holdin | `$28.82` | $387.80M | `$2.04` | `$10.43` | `$15.88` | **27.64%** | `-0.38%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| **PMTS** | CPI Card Group Inc. | `$26.09` | $303.49M | `$-21.98` | `$-17.96` | `$-6.75` | **26.80%** | `2.15%` | `4/9` | `2_HIGH_FCF_TURNAROUND · 4_CLUSTER_INSIDER_BUY` |
| **CRI** | CARTERS INC | `$32.65` | $1,198.01M | `$-19.84` | `$-5.42` | `$15.76` | **26.69%** | `0.67%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| **MSGM** | Motorsport Games Inc. | `$3.67` | $19.69M | `$0.70` | `$0.47` | `$0.34` | **26.69%** | `-1.67%` | `5/9` | `2_HIGH_FCF_TURNAROUND · 4_CLUSTER_INSIDER_BUY` |
| **HCAT** | Health Catalyst, Inc. | `$1.27` | $96.72M | `$0.83` | `$0.54` | `$1.11` | **26.58%** | `7.67%` | `4/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **IMMR** | IMMERSION CORP | `$6.93` | $230.28M | `$4.17` | `$5.82` | `$6.92` | **26.55%** | `2.11%` | `5/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **ADT** | ADT Inc. | `$9.94` | $7,261.48M | `$-10.47` | `$-15.53` | `$-8.38` | **26.54%** | `NR` | `7/9` | `2_HIGH_FCF_TURNAROUND` |
| **JILL** | J.Jill, Inc. | `$11.95` | $175.92M | `$-8.65` | `$-10.22` | `$2.21` | **26.27%** | `-2.60%` | `5/9` | `2_HIGH_FCF_TURNAROUND` |
| **YELP** | YELP INC | `$18.61` | $1,014.39M | `$0.43` | `$-0.31` | `$4.26` | **25.93%** | `-11.38%` | `7/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **AMN** | AMN HEALTHCARE SERVICES INC | `$32.82` | $1,265.63M | `$-13.46` | `$-18.52` | `$-5.65` | **25.84%** | `0.39%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| **SKYW** | SKYWEST INC | `$78.49` | $2,985.30M | `$-62.50` | `$-96.97` | `$73.88` | **25.57%** | `-5.16%` | `NR/9` | `2_HIGH_FCF_TURNAROUND` |
| **ANDG** | Andersen Group Inc. | `$50.04` | $811.43M | `$-13.11` | `$-7.40` | `$-47.25` | **25.40%** | `NR` | `NR/9` | `2_HIGH_FCF_TURNAROUND` |

## Bucket 3: Cannibal Buybacks (`Bucket_3_Cannibal_Buybacks`)

| Ticker | Company | Price | Market Cap ($M) | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | 1Y Shares % | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **AMCX** | AMC Global Media Inc. | `$9.62` | $402.78M | `$-31.01` | `$-35.26` | `$12.86` | **23.86%** | `-25.64%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **BTMD** | biote Corp. | `$0.68` | $18.64M | `$-4.34` | `$-4.29` | `$-2.72` | **39.74%** | `-25.32%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **IBTA** | Ibotta, Inc. | `$56.33` | $1,315.25M | `$5.34` | `$5.21` | `$10.21` | **6.19%** | `-20.52%` | `4/9` | `3_CANNIBAL_BUYBACKS` |
| **FOUR** | Shift4 Payments, Inc. | `$39.90` | $2,990.26M | `$-57.35` | `$-67.53` | `$-17.16` | **20.87%** | `-20.08%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **PAYC** | Paycom Software, Inc. | `$252.44` | $11,368.36M | `$-13.98` | `$-21.99` | `$13.95` | **5.80%** | `-19.97%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **YEXT** | Yext, Inc. | `$7.53` | $744.81M | `$-1.36` | `$-2.52` | `$-0.76` | **7.11%** | `-19.68%` | `7/9` | `3_CANNIBAL_BUYBACKS · 4_CLUSTER_INSIDER_BUY` |
| **PRKS** | United Parks & Resorts Inc. | `$37.08` | $1,684.81M | `$-52.10` | `$-64.88` | `$-13.19` | **8.92%** | `-16.71%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **ZD** | ZIFF DAVIS, INC. | `$50.09` | $1,658.09M | `$15.54` | `$8.40` | `$18.25` | **6.54%** | `-16.21%` | `7/9` | `3_CANNIBAL_BUYBACKS` |
| **PINS** | PINTEREST, INC. | `$20.39` | $11,880.27M | `$-2.69` | `$1.18` | `$4.37` | **10.62%** | `-16.11%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| [**NRDS**](https://bobmahalo.github.io/Single-Stock-Scan/NRDS.html) | NERDWALLET, INC. | `$7.70` | $498.19M | `$1.03` | `$2.01` | `$3.11` | **29.31%** | `-15.86%` | `8/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **BFAM** | BRIGHT HORIZONS FAMILY SOLUT | `$45.61` | $2,186.13M | `$-41.52` | `$-50.00` | `$-22.54` | **11.59%** | `-15.25%` | `8/9` | `3_CANNIBAL_BUYBACKS` |
| **DBX** | DROPBOX, INC. | `$37.06` | $8,342.21M | `$-14.49` | `$-16.59` | `$-11.89` | **10.97%** | `-15.09%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **CRM** | Salesforce, Inc. | `$169.41` | $134,850.36M | `$-44.07` | `$-64.87` | `$-36.35` | **10.71%** | `-15.05%` | `7/9` | `3_CANNIBAL_BUYBACKS` |
| **PD** | PagerDuty, Inc. | `$16.63` | $1,298.04M | `$-2.26` | `$-1.33` | `$1.13` | **9.06%** | `-14.95%` | `7/9` | `3_CANNIBAL_BUYBACKS` |
| **DIN** | Dine Brands Global, Inc. | `$35.43` | $435.61M | `$-126.31` | `$-143.12` | `$-86.47` | **12.26%** | `-14.76%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **PGNY** | Progyny, Inc. | `$36.98` | $2,723.48M | `$1.24` | `$2.75` | `$5.35` | **6.60%** | `-14.57%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| [**HOG**](https://bobmahalo.github.io/Single-Stock-Scan/HOG.html) | HARLEY-DAVIDSON, INC. | `$29.75` | $3,004.52M | `$-3.41` | `$2.82` | `$29.39` | **10.38%** | `-14.52%` | `8/9` | `3_CANNIBAL_BUYBACKS · 4_CLUSTER_INSIDER_BUY` |
| **CHTR** | CHARTER COMMUNICATIONS, INC. | `$174.64` | $20,423.18M | `$-922.84` | `$-1,217.90` | `$-160.46` | **19.24%** | `-14.26%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **BILL** | BILL Holdings, Inc. | `$61.74` | $5,302.42M | `$-27.54` | `$6.49` | `$8.80` | **7.80%** | `-14.25%` | `4/9` | `3_CANNIBAL_BUYBACKS` |
| **MIDD** | MIDDLEBY Corp | `$126.16` | $5,494.96M | `$-40.28` | `$-33.88` | `$-18.52` | **6.77%** | `-13.53%` | `4/9` | `3_CANNIBAL_BUYBACKS` |
| **CPRI** | Capri Holdings Ltd | `$16.78` | $1,734.21M | `$-13.35` | `$-19.09` | `$-6.61` | **10.61%** | `-13.26%` | `8/9` | `3_CANNIBAL_BUYBACKS` |
| **IIIV** | i3 Verticals, Inc. | `$19.82` | $588.63M | `$-4.04` | `$-6.13` | `$-5.60` | **9.05%** | `-13.10%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **SMPL** | Simply Good Foods Co | `$12.31` | $1,069.27M | `$-2.50` | `$-1.74` | `$-0.61` | **14.68%** | `-13.01%` | `5/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **CARS** | Cars.com Inc. | `$12.84` | $668.66M | `$-7.58` | `$-6.77` | `$-4.06` | **22.51%** | `-12.94%` | `6/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **ETSY** | ETSY INC | `$73.71` | $6,354.24M | `$-11.15` | `$-14.41` | `$-8.30` | **9.32%** | `-12.66%` | `4/9` | `3_CANNIBAL_BUYBACKS` |
| **TENB** | Tenable Holdings, Inc. | `$53.27` | $5,567.12M | `$-10.76` | `$-9.45` | `$-7.84` | **5.04%** | `-12.43%` | `7/9` | `3_CANNIBAL_BUYBACKS` |
| **RICK** | RCI HOSPITALITY HOLDINGS, IN | `$26.99` | $206.33M | `$-31.64` | `$-38.43` | `$1.42` | **16.84%** | `-12.34%` | `6/9` | `3_CANNIBAL_BUYBACKS · 4_CLUSTER_INSIDER_BUY` |
| **AN** | AUTONATION, INC. | `$179.19` | $5,730.97M | `$-30.15` | `$-268.86` | `$-12.65` | **0.40%** | `-12.31%` | `5/9` | `3_CANNIBAL_BUYBACKS · 4_CLUSTER_INSIDER_BUY` |
| **ZG** | ZILLOW GROUP, INC. | `$28.82` | $6,493.29M | `$0.54` | `$3.01` | `$5.11` | **4.82%** | `-12.07%` | `7/9` | `3_CANNIBAL_BUYBACKS` |
| **CROX** | Crocs, Inc. | `$153.75` | $7,030.22M | `$-32.80` | `$-41.73` | `$-8.13` | **10.73%** | `-11.92%` | `5/9` | `3_CANNIBAL_BUYBACKS · 4_CLUSTER_INSIDER_BUY` |
| **FCN** | FTI CONSULTING, INC | `$212.07` | $5,779.80M | `$-36.68` | `$-21.74` | `$2.62` | **6.12%** | `-11.73%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **YELP** | YELP INC | `$18.61` | $1,014.39M | `$0.43` | `$-0.31` | `$4.26` | **25.93%** | `-11.38%` | `7/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **HGV** | Hilton Grand Vacations Inc. | `$43.33` | $3,285.40M | `NR` | `NR` | `$-8.97` | **14.40%** | `-11.36%` | `NR/9` | `3_CANNIBAL_BUYBACKS · 4_CLUSTER_INSIDER_BUY` |
| [**PYPL**](https://bobmahalo.github.io/Single-Stock-Scan/PYPL.html) | PayPal Holdings, Inc. | `$55.33` | $45,960.32M | `$-4.77` | `$-1.91` | `$10.25` | **13.71%** | `-11.22%` | `8/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **UTMD** | UTAH MEDICAL PRODUCTS INC | `$69.86` | $199.07M | `$29.74` | `$33.48` | `$37.00` | **5.46%** | `-11.05%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **DVA** | DAVITA INC. | `$160.43` | $10,091.05M | `$-205.04` | `$-200.57` | `$-132.91` | **12.82%** | `-10.91%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| [**DXC**](https://bobmahalo.github.io/Single-Stock-Scan/DXC.html) | DXC Technology Co | `$14.58` | $2,266.76M | `$-13.47` | `$-25.16` | `$16.27` | **45.44%** | `-10.72%` | `6/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **GDDY** | GoDaddy Inc. | `$99.51` | $12,068.05M | `NR` | `NR` | `$-38.78` | **14.45%** | `-10.26%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **CVEO** | Civeo Corp | `$33.15` | $342.67M | `$-19.77` | `$-16.46` | `$6.95` | **8.62%** | `-10.23%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **DHX** | DHI GROUP, INC. | `$3.87` | $164.38M | `$-0.83` | `$-1.66` | `$-1.08` | **13.54%** | `-9.93%` | `4/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |

## Bucket 4: Cluster & C-Suite Insider Buying (`Bucket_4_Cluster_Insider_Buy`)

| Ticker | Company | Price | Market Cap ($M) | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | 1Y Shares % | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **PBLS** | Parabilis Medicines, Inc. | `$34.40` | $4,251.60M | `$3.89` | `$6.09` | `$8.13` | **NR** | `6,021.17%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **MAIR** | Madison Air Solutions Corp | `$24.95` | $13,228.15M | `$-1.03` | `$-1.88` | `$-0.85` | **NR** | `NR` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **BRVE** | Braveheart Bio, Inc. | `$27.96` | $2,512.78M | `$1.34` | `$3.81` | `$5.54` | **NR** | `1,765.60%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| [**GME**](https://bobmahalo.github.io/Single-Stock-Scan/GME.html) | GameStop Corp. | `$25.23` | $12,738.25M | `$4.34` | `$4.13` | `$15.14` | **5.81%** | `12.70%` | `6/9` | `4_CLUSTER_INSIDER_BUY` |
| **DPC** | DPC Holdings PLC | `$32.42` | $4,843.32M | `$1.17` | `$1.93` | `$4.42` | **NR** | `32.56%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **KARD** | Kardigan, Inc. | `$12.86` | $1,203.66M | `$0.71` | `$4.36` | `$5.83` | **NR** | `643.69%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **SCTX** | Scribe Therapeutics, Inc. | `$11.52` | $218.16M | `$8.81` | `$6.13` | `$6.61` | **NR** | `496.86%` | `NR/9` | `1_NET_CASH_FLOOR · 4_CLUSTER_INSIDER_BUY` |
| **LILA** | Liberty Latin America Ltd. | `$10.14` | $1,974.26M | `$-43.57` | `$-46.82` | `$-13.43` | **NR** | `-6.26%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **COHR** | COHERENT CORP. | `$239.13` | $47,098.73M | `$-13.17` | `$-3.36` | `$34.94` | **-3.89%** | `25.33%` | `6/9` | `4_CLUSTER_INSIDER_BUY` |
| **ASPE** | Aspen Neuroscience, Inc. | `$14.75` | $436.38M | `$0.16` | `$1.10` | `$-9.21` | **NR** | `NR` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **BBTX** | Bambusa Therapeutics, Inc. | `$17.48` | $908.52M | `$0.81` | `$0.90` | `$-1.64` | **NR** | `NR` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **SMMT** | Summit Therapeutics Inc. | `$24.77` | $19,810.15M | `$0.76` | `$0.67` | `$0.70` | **-2.66%** | `7.43%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| [**LRN**](https://bobmahalo.github.io/Single-Stock-Scan/LRN.html) | Stride, Inc. | `$80.45` | $3,382.83M | `$2.83` | `$21.29` | `$33.67` | **14.91%** | `-4.13%` | `7/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS · 4_CLUSTER_INSIDER_BUY` |
| **FUN** | Six Flags Entertainment Corp | `$10.39` | $1,063.00M | `$-47.73` | `$-60.39` | `$-22.78` | **NR** | `0.82%` | `4/9` | `4_CLUSTER_INSIDER_BUY` |
| **AVO** | Mission Produce, Inc. | `$10.94` | $959.20M | `$-5.05` | `$-4.62` | `$5.65` | **-0.24%** | `24.16%` | `8/9` | `4_CLUSTER_INSIDER_BUY` |
| **ADRX** | ADARx Pharmaceuticals, Inc. | `$15.03` | $1,671.24M | `$8.04` | `$5.07` | `$5.17` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR · 4_CLUSTER_INSIDER_BUY` |
| **ATTO** | Attovia Therapeutics, Inc. | `$15.01` | $686.15M | `$2.44` | `$8.54` | `$8.70` | **NR** | `654.04%` | `NR/9` | `1_NET_CASH_FLOOR · 4_CLUSTER_INSIDER_BUY` |
| **AVR** | Anteris Technologies Global  | `$5.71` | $556.20M | `$2.06` | `$2.07` | `$2.33` | **-16.81%** | `136.65%` | `3/9` | `4_CLUSTER_INSIDER_BUY` |
| **ET** | Energy Transfer LP | `NR` | NR | `$-20.26` | `$-19.03` | `NR` | **NR** | `0.32%` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| **UTI** | UNIVERSAL TECHNICAL INSTITUT | `$21.17` | $1,166.44M | `$-2.74` | `$-5.56` | `$5.61` | **-1.05%** | `1.23%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **CGON** | CG Oncology, Inc. | `$80.25` | $7,167.84M | `$0.21` | `$10.66` | `$10.98` | **-2.64%** | `10.73%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **SUJA** | SUJA LIFE, INC. | `$5.55` | $132.15M | `NR` | `NR` | `NR` | **NR** | `NR` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **MSM** | MSC INDUSTRIAL DIRECT CO INC | `$113.72` | $6,352.48M | `$-8.29` | `$4.23` | `$11.31` | **3.54%** | `0.12%` | `8/9` | `4_CLUSTER_INSIDER_BUY` |
| [**ALMS**](https://bobmahalo.github.io/Single-Stock-Scan/ALMS.html) | ALUMIS INC. | `$4.19` | $541.74M | `$0.17` | `$2.57` | `$2.93` | **-59.24%** | `24.19%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **QNT** | Quantinuum Inc. | `$51.71` | $1,903.38M | `$51.73` | `$49.68` | `$-8.62` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR · 4_CLUSTER_INSIDER_BUY` |
| **RAPP** | Rapport Therapeutics, Inc. | `$22.66` | $1,343.57M | `$6.51` | `$6.41` | `$6.60` | **-9.02%** | `24.38%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **NTSK** | Netskope Inc | `$34.44` | $14,171.83M | `$0.52` | `$-0.64` | `$0.00` | **-0.39%** | `68.19%` | `6/9` | `4_CLUSTER_INSIDER_BUY` |
| **CV** | CapsoVision, Inc | `$6.15` | $329.70M | `NR` | `NR` | `$0.49` | **-8.88%** | `14.44%` | `3/9` | `4_CLUSTER_INSIDER_BUY` |
| **UBER** | Uber Technologies, Inc | `$60.54` | $123,616.51M | `$-4.01` | `$-11.87` | `$7.69` | **8.43%** | `-1.73%` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| **BLSM** | BlossomHill Therapeutics, In | `$10.75` | $341.69M | `$7.08` | `NR` | `$6.64` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR · 4_CLUSTER_INSIDER_BUY` |
| **FBIN** | Fortune Brands Innovations,  | `$46.59` | $5,519.78M | `$-19.94` | `$-15.91` | `NR` | **10.05%** | `-1.38%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **AMR** | Alpha Metallurgical Resource | `$129.62` | $1,641.32M | `$25.13` | `$7.16` | `$114.49` | **NR** | `-1.52%` | `4/9` | `4_CLUSTER_INSIDER_BUY` |
| **PMTS** | CPI Card Group Inc. | `$26.09` | $303.49M | `$-21.98` | `$-17.96` | `$-6.75` | **26.80%** | `2.15%` | `4/9` | `2_HIGH_FCF_TURNAROUND · 4_CLUSTER_INSIDER_BUY` |
| **TUSK** | MAMMOTH ENERGY SERVICES, INC | `$3.19` | $153.29M | `$0.19` | `$0.62` | `$5.43` | **-93.19%** | `-0.14%` | `4/9` | `4_CLUSTER_INSIDER_BUY` |
| **ANGX** | Angel Studios, Inc. | `$4.38` | $830.29M | `$-0.18` | `$-0.90` | `NR` | **NR** | `20.76%` | `4/9` | `4_CLUSTER_INSIDER_BUY` |
| **VANI** | Vivani Medical, Inc. | `$1.45` | $130.79M | `$-0.03` | `$-0.07` | `$0.15` | **-19.66%** | `23.65%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **CTEV** | Claritev Corp | `$22.80` | $389.31M | `$-276.41` | `$-280.77` | `$-256.48` | **-7.14%** | `3.32%` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| **CDNL** | Cardinal Infrastructure Grou | `$5.40` | $111.22M | `NR` | `NR` | `$1.53` | **-10.59%** | `NR` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **BSX** | BOSTON SCIENTIFIC CORP | `$42.72` | $61,921.50M | `$-8.20` | `$-7.88` | `$0.02` | **5.38%** | `-2.22%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **GLOO** | Gloo Holdings, Inc. | `$1.99` | $181.26M | `$-0.25` | `$-0.46` | `$-0.14` | **-35.40%** | `1,002.53%` | `5/9` | `4_CLUSTER_INSIDER_BUY` |

## Deep Tangible Book Discount (`TBV >= 80%` of Price — `176` Non-Cash-Floor Qualifiers)

| Ticker | Company | Price | Market Cap ($M) | TBV/Price % | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **SDOT** | Sadot Group Inc. | `$1.49` | $2.54M | **467.02%** | `NR` | `NR` | `$6.94` | `NR` | `NR/9` | `—` |
| **PSEC** | PROSPECT CAPITAL CORP | `$1.18` | $654.46M | **439.31%** | `NR` | `NR` | `$5.16` | `NR` | `NR/9` | `—` |
| **TTGT** | TechTarget, Inc. | `$1.58` | $115.01M | **426.46%** | `$0.34` | `$-2.70` | `$6.74` | `6.65%` | `5/9` | `—` |
| **MBIO** | MUSTANG BIO, INC. | `$0.24` | $1.62M | **407.40%** | `$2.12` | `$1.41` | `$0.98` | `NR` | `NR/9` | `—` |
| **SGA** | SAGA COMMUNICATIONS INC | `$5.65` | $35.90M | **390.06%** | `$2.89` | `$-0.17` | `$22.04` | `-13.44%` | `NR/9` | `—` |
| **EONR** | EON Resources Inc. | `$0.25` | $13.90M | **381.12%** | `$-0.16` | `$-0.74` | `$0.95` | `NR` | `1/9` | `4_CLUSTER_INSIDER_BUY` |
| **AWX** | AVALON HOLDINGS CORP | `$2.74` | $10.68M | **380.82%** | `$-5.89` | `$-7.57` | `$10.43` | `17.86%` | `5/9` | `—` |
| **GWAV** | Greenwave Technology Solutio | `$1.43` | $4.26M | **373.63%** | `NR` | `NR` | `$5.34` | `NR` | `3/9` | `—` |
| **AMS** | AMERICAN SHARED HOSPITAL SER | `$0.94` | $6.25M | **340.36%** | `$0.44` | `$-1.32` | `$3.19` | `NR` | `5/9` | `—` |
| **ICMB** | Investcorp Credit Management | `$0.99` | $14.25M | **306.26%** | `NR` | `NR` | `$3.02` | `NR` | `NR/9` | `—` |
| **TLRY** | Tilray Brands, Inc. | `$1.83` | $271.19M | **305.52%** | `$0.34` | `$0.58` | `$5.61` | `NR` | `3/9` | `4_CLUSTER_INSIDER_BUY` |
| **AMPY** | Amplify Energy Corp. | `$3.46` | $138.41M | **302.17%** | `$0.11` | `$-2.63` | `$10.46` | `NR` | `7/9` | `—` |
| **CLW** | Clearwater Paper Corp | `$16.42` | $265.05M | **298.85%** | `$-35.73` | `$-14.60` | `$49.07` | `21.43%` | `6/9` | `4_CLUSTER_INSIDER_BUY` |
| **REI** | RING ENERGY, INC. | `$1.01` | $264.45M | **279.57%** | `$-0.00` | `$-1.96` | `$2.84` | `NR` | `4/9` | `4_CLUSTER_INSIDER_BUY` |
| **AFCG** | Advanced Flower Capital Inc. | `$3.30` | $73.93M | **259.10%** | `NR` | `NR` | `$8.55` | `NR` | `NR/9` | `—` |
| **CION** | CION Investment Corp | `$5.17` | $254.60M | **255.09%** | `NR` | `NR` | `$13.20` | `NR` | `NR/9` | `—` |
| **SHOE** | SHOE STATION GROUP INC | `$9.57` | $253.06M | **241.35%** | `$-9.38` | `$3.79` | `$23.10` | `18.12%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **BCIC** | BCP Investment Corp | `$5.60` | $69.38M | **234.46%** | `NR` | `NR` | `$13.13` | `NR` | `NR/9` | `—` |
| **HFFG** | HF Foods Group Inc. | `$1.46` | $81.18M | **232.58%** | `NR` | `NR` | `$3.40` | `17.11%` | `4/9` | `—` |
| **TPVG** | TriplePoint Venture Growth B | `$3.67` | $150.10M | **226.47%** | `NR` | `NR` | `$8.32` | `NR` | `NR/9` | `—` |
| **OFS** | OFS Capital Corp | `$3.28` | $43.95M | **224.89%** | `NR` | `NR` | `$7.38` | `NR` | `NR/9` | `—` |
| **PNNT** | PENNANTPARK INVESTMENT CORP | `$2.87` | $187.07M | **221.73%** | `NR` | `NR` | `$6.35` | `NR` | `NR/9` | `—` |
| **PFX** | PhenixFIN Corp | `$39.02` | $74.93M | **220.85%** | `NR` | `NR` | `$86.17` | `NR` | `NR/9` | `—` |
| **GTIM** | Good Times Restaurants Inc. | `$1.29` | $13.64M | **217.24%** | `NR` | `NR` | `$2.81` | `19.24%` | `NR/9` | `—` |
| **SCM** | Stellus Capital Investment C | `$5.85` | $164.85M | **211.91%** | `NR` | `NR` | `$12.40` | `NR` | `NR/9` | `—` |
| [**LOVE**](https://bobmahalo.github.io/Single-Stock-Scan/LOVE.html) | Lovesac Co | `$6.35` | $90.18M | **210.24%** | `$-11.59` | `$-8.48` | `$13.35` | `18.68%` | `6/9` | `4_CLUSTER_INSIDER_BUY` |
| **HOV** | HOVNANIAN ENTERPRISES INC | `$60.92` | $390.60M | **209.59%** | `NR` | `NR` | `$127.68` | `50.64%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **NC** | NACCO INDUSTRIES INC | `$29.05` | $219.26M | **203.13%** | `$-8.81` | `$-0.50` | `$59.00` | `NR` | `5/9` | `—` |
| **ASIX** | AdvanSix Inc. | `$12.70` | $343.01M | **201.57%** | `$-14.37` | `$-16.92` | `$25.60` | `1.13%` | `NR/9` | `—` |
| **NUS** | NU SKIN ENTERPRISES, INC. | `$5.22` | $254.10M | **199.27%** | `$-2.14` | `$-1.26` | `$10.40` | `-10.33%` | `7/9` | `—` |
| **CLNE** | Clean Energy Fuels Corp. | `$1.30` | $286.64M | **192.20%** | `$-0.75` | `$-0.62` | `$2.50` | `15.63%` | `4/9` | `2_HIGH_FCF_TURNAROUND · 4_CLUSTER_INSIDER_BUY` |
| [**GCO**](https://bobmahalo.github.io/Single-Stock-Scan/GCO.html) | GENESCO INC | `$26.70` | $287.50M | **191.84%** | `$-60.27` | `$-30.88` | `$51.22` | `10.05%` | `7/9` | `3_CANNIBAL_BUYBACKS · 4_CLUSTER_INSIDER_BUY` |
| **AVXL** | ANAVEX LIFE SCIENCES CORP. | `$0.63` | $58.73M | **191.46%** | `NR` | `NR` | `$1.21` | `NR` | `NR/9` | `—` |
| **BKV** | BKV Corp | `$10.98` | $1,185.75M | **187.85%** | `$-12.84` | `$-15.87` | `$20.63` | `3.49%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **RVII** | Robinhood Ventures Fund II | `$12.60` | $114.19M | **184.28%** | `NR` | `NR` | `$23.21` | `NR` | `NR/9` | `—` |
| **CCAP** | Crescent Capital BDC, Inc. | `$9.65` | $355.56M | **183.63%** | `NR` | `NR` | `$17.72` | `NR` | `NR/9` | `—` |
| **HRZN** | Horizon Technology Finance C | `$3.12` | $203.55M | **177.92%** | `NR` | `NR` | `$5.56` | `NR` | `NR/9` | `—` |
| **NCMI** | National CineMedia, Inc. | `$1.29` | $121.76M | **172.72%** | `$-0.01` | `$-3.34` | `$2.23` | `15.11%` | `5/9` | `2_HIGH_FCF_TURNAROUND` |
| **BTU** | PEABODY ENERGY CORP | `$15.37` | $1,873.60M | **170.90%** | `$0.20` | `$-4.11` | `$26.27` | `NR` | `NR/9` | `—` |
| **NMFC** | New Mountain Finance Corp | `$6.26` | $591.74M | **170.35%** | `NR` | `NR` | `$10.67` | `NR` | `NR/9` | `—` |

---

<details markdown="1">
<summary><b>📖 Open SEC Data Lake Methodology, `68`-Column Schema Dictionary & Forensic Formulas (Click to Expand)</b></summary>

### 1. Why a Normalized SEC XBRL Data Lake?
Publicly traded U.S. companies file quarterly (`10-Q`) and annual (`10-K`) financial statements with the SEC using XBRL (`us-gaap` taxonomy). Because different CPA firms use different XBRL tags for identical economic concepts, raw SEC queries frequently return blank cells (`NR`). Our ingestion layer maps ranked tag hierarchies and derived accounting identities ([`xbrl_aliases.yaml`](https://bobmahalo.github.io/morning-briefing/data/xbrl_aliases.yaml)) across **`5,349` active `10-K`/`10-Q` SEC filers** (`3,922` operating companies + `1,427` Financials/REITs), computes discrete Q4 values ($\text{FY} - \text{YTD}_3$), applies 1,000x share-unit scaling guards, and exports **`68` standardized columns**.

### 2. Schema Separation: Un-Opinionated Building Blocks vs. Strategy Buckets

| Column Group | Column Names / Examples | Intended Use Case |
| :--- | :--- | :--- |
| **Identity & Classification (`Cols 1–8`)** | `Ticker`, `CIK`, `Company_Name`, `Exchange`, `SIC_Code`, `SIC_Description`, `Is_Financial_Or_REIT`, `Latest_Period_End` | Universe filtering, sector/SIC peer benchmarking, and filing freshness checks. |
| **Market Pricing & Enterprise Scale (`Cols 9–13`)** | `Share_Price`, `Google_Sheets_Live_Price_Formula`, `Shares_Outstanding_M`, `Market_Cap_M`, `Enterprise_Value_M` | Live valuation multiples and Google Sheets integration. |
| **Per-Share Liquidation Floors & Yields (`Cols 14–24`)** | `Net_Cash_Ex_Debt_Per_Share`, `Graham_NCAV_Per_Share`, `Tangible_Book_Per_Share`, `FCF_Per_Share_TTM`, `FCF_to_Price_Yield_Pct`, `EBIT_to_EV_Yield_Pct` | Downside floor anchoring and inverted yield ranking (avoids negative-denominator P/E distortion). |
| **Raw TTM Flow & Balance Sheet Totals (`Cols 25–39`)** | `Revenue_TTM_M`, `Operating_Income_TTM_M`, `Net_Income_TTM_M`, `Operating_Cash_Flow_TTM_M`, `Free_Cash_Flow_TTM_M`, `Total_Cash_M`, `Total_Debt_M`, `Total_Liabilities_M`, `Stock_Buybacks_TTM_M`, `Stock_Issued_TTM_M`, `Dividends_Paid_TTM_M` | Raw dollar building blocks ($M) so external quants can construct any custom formula without re-parsing SEC filings. |
| **Efficiency, Growth & Share Dilution (`Cols 40–50`)** | `Gross_Margin_TTM_Pct`, `Operating_Margin_TTM_Pct`, `ROIC_TTM_Pct`, `ROIC_5Y_Median_Pct`, `Current_Ratio`, `Revenue_5Y_CAGR_Pct`, `Share_Count_1Y_Change_Pct`, `Share_Count_5Y_CAGR_Pct`, `Shareholder_Yield_Pct` | Quality compounder screening, capital allocation audits, and cannibal buyback tracking. |
| **Forensic Accounting & Insider Flow (`Cols 51–60`)** | `Piotroski_F_Score`, `Altman_Z_Score`, `Altman_Zone`, `Beneish_M_Score`, `SBC_Pct_OCF_TTM`, `Insider_Open_Market_Buys_12M`, `Insider_C_Suite_Buyers_12M`, `Insider_Net_Buy_USD_12M` | Solvency verification, earnings manipulation screening, and OpenInsider Form 4 cluster tracking. |
| **Optional Strategy Sieves (`Cols 61–68`)** | `Is_Dilution_Vampire` (`487` flagged), `Bucket_1_Net_Cash_Floor` (`152`), `Bucket_2_High_FCF_Turnaround` (`121`), `Bucket_3_Cannibal_Buybacks` (`302`), `Bucket_4_Cluster_Insider_Buy` (`393`), `Buckets_Count` | Optional deep-value hunting buckets feeding our `24`-stock Stage 1 Convergence Shortlist. |

### 3. Core Mathematical & Forensic Formulas

| Metric | Exact Mathematical Formula | Institutional Interpretation |
| :--- | :--- | :--- |
| **Net Cash (Ex-Debt) / Share** | $$\frac{\text{Cash \& ST Investments} - \text{Total Debt}}{N_{\text{diluted}}}$$ | Hard net cash cushion per share after extinguishing 100% of funded debt. |
| **Graham NCAV / Share** | $$\frac{\text{Current Assets} - \text{Total Liabilities} - \text{Preferred Stock}}{N_{\text{diluted}}}$$ | Benjamin Graham Net-Net liquidation floor (strict arbitrage requires $P \le 0.67 \times \text{NCAV}$). |
| **Tangible Book Value (TBV) / Share** | $$\frac{\text{Stockholders' Equity} - \text{Goodwill} - \text{Intangibles}}{N_{\text{diluted}}}$$ | Physical net worth per share stripping out M&A accounting goodwill. |
| **Altman Z-Score (5-Factor)** | $$Z = 1.2 X_1 + 1.4 X_2 + 3.3 X_3 + 0.6 X_4 + 0.999 X_5$$ | Solvency index across Operating Universe (`> 2.99` Safe, `1.81–2.99` Grey, `< 1.81` Distress). |
| **Period-Locked Flows & CapEx Guard** | $\text{FCF}_t = \text{OCF}_t - \text{CapEx}_t \le \text{OCF}_t$ (same column `TTM` or `FY`) | Zero stale-FY backfill onto active TTM rows; fails closed (`FCF = NR`) on missing or negative same-period CapEx. |
| **Bucket 1 vs. Deep TBV Split** | `Bucket_1`: Net Cash `>= 50%` (`NCAV > 0`) or NCAV `>= 50%`; Deep TBV (`>= 80%`) tracked separately | Keeps leveraged asset discounts out of liquid cash floors while surfacing `176` Deep TBV names separately. |
| **Step A Dilution Quarantine** | (`FCF < 0` & `1Y Shares > +15%` or `Stock_Issued >= 10% MCap` or `< 4Q` runway) or (`OCF < 0` & `Beneish M > -1.78`) | Quarantines `487` chronic equity diluters (`Is_Dilution_Vampire = True`). |

</details>
