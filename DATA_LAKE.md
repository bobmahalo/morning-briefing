# 🗄️ Open SEC XBRL Data Lake & Wide-Net Market Scanner
**Generated:** 2026-12-20 01:28 UTC | **Coverage:** `5,309` Active `10-K`/`10-Q` SEC Filers (`3,885` Operating + `1,424` Fin/REIT · `68` Normalized Columns) | **Quotes:** `2026-12-20 00:59:42 UTC` (`Fresh`)

[☕ Daily Morning Briefing](https://bobmahalo.github.io/morning-briefing/) | [🗂️ Single Stock Directory](https://bobmahalo.github.io/Single-Stock-Scan/) | [🗄️ Open SEC Data Lake](https://bobmahalo.github.io/morning-briefing/DATA_LAKE.html)

> **🏛️ True Stock Ownership & Custody Education:** Holding shares in broker "Street Name" means you only hold a beneficial entitlement while Cede & Co. holds legal title. Learn how Direct Registration (DRS) protects your shares from broker insolvency and short-lending at **[WhyDRS.org](https://www.whydrs.org)** ([Advocacy](https://www.whydrs.org/advocacy) | [Free Resources](https://www.whydrs.org/free-resources)).

> **Disclaimer:** *This report and open dataset are for educational and informational purposes only and do not constitute financial advice. The author is not a licensed financial advisor. All investments carry risk, and you should conduct your own due diligence before making any financial decisions.*

## 1. Centralized SEC XBRL Data Lake (Direct Download & Query Endpoints)

Instead of burning paid API tokens querying slow-moving quarterly balance sheets one ticker at a time, this repository compiles the SEC EDGAR nightly bulk archives (`companyfacts.zip` + `submissions.zip`, `~2.8 GB` raw XBRL) through a deterministic CPA tag-fallback normalizer into a compact **`~2.6 MB`** dataset covering **`5,309` `10-K`/`10-Q` companies** across **`68` columns**. `SIC 6000–6799` Financials & REITs are retained in the master table (`Is_Financial_Or_REIT = True`) while excluded from operating Hunting Buckets and Stage 1 (alongside stale or deregistered/regime-shifted filers) and surfaced separately in `Financial_REIT_Signals.csv` (`256` pinned signals). Updated every weekend.

| Dataset Artifact | Scope & Row Count | Format | Direct Download / Query Link | Raw GitHub Endpoint (For Scripts & Bots) |
| :--- | :--- | :---: | :---: | :---: |
| **Master Universe (All Scanned Filers)** | `5,309` rows × `68` cols | `CSV` | [📥 Download CSV](https://bobmahalo.github.io/morning-briefing/data/Master_Universe_All_Stocks.csv) | [`raw/.../Master_Universe_All_Stocks.csv`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/Master_Universe_All_Stocks.csv) |
| **Master Universe SQLite Database** | `5,309` rows (`master_universe` table) | `SQLite3` | [📥 Download SQLite](https://bobmahalo.github.io/morning-briefing/data/master_universe.sqlite) | [`raw/.../master_universe.sqlite`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/master_universe.sqlite) |
| **Non-Dilutive Operating Hunting Buckets** | `702` fresh operating rows (`>= 1` bucket, non-Fin/REIT) | `CSV` | [📥 Download CSV](https://bobmahalo.github.io/morning-briefing/data/Hunting_Buckets_Sub5_and_DeepValue.csv) | [`raw/.../Hunting_Buckets_Sub5_and_DeepValue.csv`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/Hunting_Buckets_Sub5_and_DeepValue.csv) |
| **Stage 1 Forensic Convergence Shortlist** | `27` fresh operating multi-bucket survivors | `CSV` | [📥 Download CSV](https://bobmahalo.github.io/morning-briefing/data/Stage1_Convergence_Shortlist.csv) | [`raw/.../Stage1_Convergence_Shortlist.csv`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/Stage1_Convergence_Shortlist.csv) |
| **Financials & REITs Pinned Signals** | `256` fresh `SIC 6000–6799` buyback/insider signals | `CSV` | [📥 Download CSV](https://bobmahalo.github.io/morning-briefing/data/Financial_REIT_Signals.csv) | [`raw/.../Financial_REIT_Signals.csv`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/Financial_REIT_Signals.csv) |
| **CPA XBRL Tag Fallback Dictionary** | Ranked `us-gaap` aliases & derived identities | `YAML` | [📥 View YAML](https://bobmahalo.github.io/morning-briefing/data/xbrl_aliases.yaml) | [`raw/.../xbrl_aliases.yaml`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/xbrl_aliases.yaml) |

<details markdown="1">
<summary>⚡ <b>Quick-Start Code Snippets: Query All `5,309` Stocks in 1 Line (Python, SQLite, Google Sheets — Zero API Tokens)</b></summary>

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
> Every weekend, the bulk scanner rebuilds all `5,309` rows from scratch out of the SEC EDGAR bulk archives. If a contributor manually edits a CSV, the next weekend refresh will overwrite it—and manual CSV edits cannot be audited for lookahead bias or unit errors.

| Contribution Type | Where It Lives in the Pipeline | How to Propose an Upgrade | Community Benefit |
| :--- | :--- | :--- | :--- |
| **1. Missing CPA XBRL Tag Fallback** | [`xbrl_aliases.yaml`](https://bobmahalo.github.io/morning-briefing/data/xbrl_aliases.yaml) | Identify a ticker where a standard GAAP line item shows `NR` due to an unusual CPA taxonomy tag and submit the `us-gaap:TagName` rank order. | Eliminates blank cells across all filers using that accounting convention. |
| **2. New Un-Opinionated Fundamental Column** | `models/wide_net_scoreboard.py` | Propose a deterministic accounting ratio or balance-sheet metric built from SEC `10-K`/`10-Q` line items (e.g., Interest Coverage, Cash Conversion Cycle, Gross Profitability). | Once verified by `pytest`, our weekend engine compiles and hosts your column across all `5,309` stocks automatically every week. |
| **3. Custom Strategy Sieve / Factor Idea** | Community Discussion / PR | Use Columns `1–60` (pure fundamentals & forensics) to test your own risk-tolerance rules, then share high-signal mathematical sieves for review. | Shared alpha discovery without duplicating `2.8 GB` SEC data pulls. |

</details>

---

## 2. Wide-Net Market Scanner: Universe Health & 4 Hunting Buckets

- **Total SEC `10-K`/`10-Q` Filers Scanned:** `5,309` (`3,885` Operating + `1,424` `SIC 6000–6799` Fin/REIT) — Operating breakdown: `3,413` non-dilutive + `472` quarantined by Step A Dilution Sieve (`498` total flagged across full lake)
- **Companies with Live Exchange Price:** `4,341` (`1,157` trading at `<= $5.00/sh`)
- **Stage 1 Multi-Bucket Forensic Survivors:** `27` companies passing all binary solvency, dilution, and F-Score gates

### Summary of the 4 Hunting Buckets

| Hunting Bucket | Total Qualifiers | Sub-$5.00 (`<= $5`) | `$5.01 - $20.00` | `> $20.00` |
| :--- | ---: | ---: | ---: | ---: |
| **1. Net Cash Floor / Graham NCAV (`Bucket_1_Net_Cash_Floor`)** | **155** | `88` | `53` | `14` |
| **2. High-FCF Deep Value Turnaround (`Bucket_2_High_FCF_Turnaround`)** | **125** | `34` | `41` | `50` |
| **3. Cannibal Share Buybacks (`Bucket_3_Cannibal_Buybacks`)** | **300** | `9` | `49` | `242` |
| **4. C-Suite / Cluster Insider Buying (`Bucket_4_Cluster_Insider_Buy`)** | **278** | `121` | `74` | `77` |
| **Supplemental: Deep Tangible Book Discount (`TBV >= 80%`, Ex-Bucket 1)** | **186** | `43` | `85` | `58` |

## Bucket 1: Net Cash Floor & Graham NCAV (`Bucket_1_Net_Cash_Floor`)

| Ticker | Company | Price | Market Cap ($M) | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | 1Y Shares % | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **SGLY** | Singularity Future Technolog | `$1.72` | $9.63M | `$8.73` | `$8.02` | `$8.22` | **NR** | `-23.22%` | `1/9` | `1_NET_CASH_FLOOR` |
| **ENSC** | Ensysce Biosciences, Inc. | `$0.33` | $6.32M | `$1.52` | `$1.39` | `$1.41` | **NR** | `449.43%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **WETH** | Wetouch Technology Inc. | `$0.86` | $38.28M | `$3.81` | `$3.97` | `$4.32` | **NR** | `272.29%` | `5/9` | `1_NET_CASH_FLOOR` |
| **CTNT** | CHEETAH NET SUPPLY CHAIN SER | `$1.28` | $3.42M | `$4.83` | `$32.40` | `$32.67` | **NR** | `66.91%` | `4/9` | `1_NET_CASH_FLOOR` |
| **KLRS** | Kalaris Therapeutics, Inc. | `$1.00` | $23.78M | `$3.42` | `$1.83` | `$1.99` | **NR** | `27.28%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **SRXH** | SRX Global Inc. | `$0.59` | $12.04M | `$1.89` | `$3.10` | `$3.11` | **NR** | `3,258.64%` | `2/9` | `1_NET_CASH_FLOOR` |
| **PLRX** | PLIANT THERAPEUTICS, INC. | `$0.59` | $36.30M | `$1.83` | `$1.63` | `$2.04` | **-183.98%** | `0.88%` | `2/9` | `1_NET_CASH_FLOOR` |
| **MSAI** | MultiSensor AI Holdings, Inc | `$3.17` | $7.03M | `$9.15` | `$10.17` | `$12.05` | **NR** | `155.76%` | `3/9` | `1_NET_CASH_FLOOR` |
| **AVZO** | Avenzo Therapeutics, Inc. | `$6.16` | $33.17M | `$16.85` | `$16.99` | `$17.14` | **NR** | `1.47%` | `4/9` | `1_NET_CASH_FLOOR` |
| **PHUN** | Phunware, Inc. | `$1.54` | $31.84M | `$4.17` | `$3.94` | `$3.96` | **NR** | `2.42%` | `2/9` | `1_NET_CASH_FLOOR` |
| **MRLN** | Merlin, Inc. | `$0.66` | $68.51M | `$1.54` | `$1.21` | `$-0.25` | **NR** | `45.22%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **PEW** | GrabAGun Digital Holdings In | `$1.29` | $38.17M | `$2.99` | `$2.84` | `$3.38` | **-47.93%** | `-1.41%` | `3/9` | `1_NET_CASH_FLOOR` |
| **BCYC** | BICYCLE THERAPEUTICS PLC | `$2.91` | $203.64M | `$6.52` | `$6.80` | `$7.22` | **-86.94%** | `0.98%` | `1/9` | `1_NET_CASH_FLOOR` |
| **AIFA** | All In FutureTech Alliance,  | `$2.76` | $17.72M | `$6.15` | `$3.08` | `$4.26` | **NR** | `-1.52%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **IMA** | ImageneBio, Inc. | `$3.21` | $39.98M | `$6.71` | `$9.33` | `$10.29` | **NR** | `11.40%` | `3/9` | `1_NET_CASH_FLOOR` |
| **XLO** | Xilio Therapeutics, Inc. | `$8.54` | $60.33M | `$16.45` | `$8.48` | `$9.66` | **-95.52%** | `-86.54%` | `5/9` | `1_NET_CASH_FLOOR` |
| **FBIO** | Fortress Biotech, Inc. | `$1.86` | $62.77M | `$3.58` | `$3.18` | `$4.74` | **NR** | `1.95%` | `4/9` | `1_NET_CASH_FLOOR · 4_CLUSTER_INSIDER_BUY` |
| **ZEO** | Zeo Energy Corp. | `$0.22` | $1.21M | `$0.41` | `$1.65` | `$-0.98` | **57.13%** | `NR` | `4/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND · 4_CLUSTER_INSIDER_BUY` |
| **SCYX** | SCYNEXIS INC | `$2.49` | $24.78M | `$4.56` | `$4.16` | `$5.93` | **NR** | `89.87%` | `4/9` | `1_NET_CASH_FLOOR` |
| **INVE** | INVE Technologies, Inc. | `$2.04` | $48.67M | `$3.60` | `$3.38` | `$5.49` | **NR** | `0.44%` | `3/9` | `1_NET_CASH_FLOOR` |
| **JAGU** | Jaguar Uranium Corp. | `$0.50` | $10.15M | `$0.88` | `$0.80` | `$1.20` | **NR** | `123.53%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **EDSA** | Edesa Biotech, Inc. | `$2.30` | $19.17M | `$3.84` | `$3.56` | `$3.79` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR` |
| **RNA** | Atrium Therapeutics, Inc. | `$7.22` | $155.75M | `$10.73` | `$9.23` | `$9.50` | **-39.91%** | `-0.40%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **NNE** | Nano Nuclear Energy Inc. | `$7.04` | $380.03M | `$10.38` | `$10.35` | `$11.00` | **NR** | `36.84%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **CLYD** | Clywedog Therapeutics Holdin | `$7.38` | $26.70M | `$10.86` | `$9.14` | `$10.62` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR` |
| **JANX** | Janux Therapeutics, Inc. | `$10.48` | $641.20M | `$15.12` | `$14.50` | `$14.90` | **-8.45%** | `1.72%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **NNDM** | Nano Dimension Ltd. | `$1.11` | $220.04M | `$1.56` | `$1.98` | `$2.78` | **NR** | `-4.32%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **MED** | MEDIFAST INC | `$10.33` | $115.52M | `$13.58` | `$12.74` | `$16.12` | **-3.35%** | `1.74%` | `4/9` | `1_NET_CASH_FLOOR` |
| **EROC** | ERock, Inc. | `$8.22` | $395.99M | `$10.61` | `$2.11` | `NR` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR` |
| **MYPS** | PLAYSTUDIOS, Inc. | `$5.89` | $70.94M | `$7.59` | `$6.29` | `$8.07` | **28.58%** | `-4.18%` | `5/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **NB** | NIOCORP DEVELOPMENTS LTD | `$2.15` | $314.92M | `$2.75` | `$2.59` | `$2.93` | **NR** | `99.89%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **YARW** | Yarrow Bioscience, Inc. | `$15.50` | $236.14M | `$17.97` | `$17.55` | `$17.56` | **NR** | `-8.58%` | `1/9` | `1_NET_CASH_FLOOR` |
| **MBLY** | Mobileye Global Inc. | `$4.52` | $1,140.87M | `$5.09` | `$5.76` | `$9.19` | **27.79%** | `16.85%` | `5/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **DUKR** | DUKE Robotics Corp. | `$1.65` | $5.65M | `$1.84` | `$1.68` | `$1.75` | **NR** | `56.08%` | `4/9` | `1_NET_CASH_FLOOR` |
| **ALDX** | Aldeyra Therapeutics, Inc. | `$1.08` | $65.19M | `$1.15` | `$0.58` | `$0.58` | **NR** | `0.32%` | `NR/9` | `1_NET_CASH_FLOOR · 4_CLUSTER_INSIDER_BUY` |
| [**KROS**](https://bobmahalo.github.io/Single-Stock-Scan/KROS.html) | Keros Therapeutics, Inc. | `$12.03` | $236.08M | `$12.45` | `$13.22` | `$14.22` | **-20.45%** | `-35.59%` | `6/9` | `1_NET_CASH_FLOOR` |
| **LGL** | LGL GROUP INC | `$6.70` | $84.51M | `$6.89` | `$6.86` | `$6.81` | **NR** | `128.02%` | `4/9` | `1_NET_CASH_FLOOR` |
| **FCEL** | FUELCELL ENERGY INC | `$7.50` | $600.69M | `$7.57` | `$6.38` | `$11.55` | **NR** | `67.89%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **ELOX** | Eloxx Pharmaceuticals, Inc. | `$14.10` | $57.62M | `$13.77` | `$10.05` | `$10.05` | **NR** | `1,787.34%` | `2/9` | `1_NET_CASH_FLOOR` |
| **CABR** | Caring Brands, Inc. | `$0.70` | $8.00M | `$0.66` | `$0.68` | `$0.46` | **NR** | `-16.26%` | `NR/9` | `1_NET_CASH_FLOOR` |

## Bucket 2: High-FCF Deep Value Turnarounds (`Bucket_2_High_FCF_Turnaround`)

| Ticker | Company | Price | Market Cap ($M) | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | 1Y Shares % | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| [**SNDK**](https://bobmahalo.github.io/Single-Stock-Scan/SNDK.html) | Sandisk Corp | `$96.55` | $13,738.04M | `$34.68` | `$54.07` | `$92.34` | **126.40%** | `-2.91%` | `7/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **FLUX** | Flux Power Holdings, Inc. | `$0.20` | $4.39M | `$-0.36` | `$-0.17` | `$-0.05` | **113.05%** | `2.92%` | `3/9` | `2_HIGH_FCF_TURNAROUND` |
| **LIVE** | LIVE VENTURES Inc | `$6.14` | $18.77M | `$-19.90` | `$-39.03` | `$7.22` | **90.39%** | `-0.48%` | `NR/9` | `2_HIGH_FCF_TURNAROUND` |
| **MKTW** | MARKETWISE, INC. | `$19.95` | $58.55M | `$7.34` | `$-124.76` | `$-23.43` | **88.99%** | `12.97%` | `3/9` | `2_HIGH_FCF_TURNAROUND` |
| **EBS** | Emergent BioSolutions Inc. | `$4.88` | $250.91M | `$-6.57` | `$-2.41` | `$1.18` | **75.09%** | `-2.10%` | `7/9` | `2_HIGH_FCF_TURNAROUND` |
| **PLTK** | Playtika Holding Corp. | `$1.78` | $681.16M | `$-5.03` | `$-7.61` | `$-6.27` | **70.66%** | `1.76%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| [**CRMD**](https://bobmahalo.github.io/Single-Stock-Scan/CRMD.html) | CorMedix Inc. | `$5.61` | $446.21M | `$4.42` | `$0.59` | `$1.05` | **68.99%** | `0.95%` | `6/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND · 4_CLUSTER_INSIDER_BUY` |
| [**DLTH**](https://bobmahalo.github.io/Single-Stock-Scan/DLTH.html) | DULUTH HOLDINGS INC. | `$2.78` | $98.32M | `$-1.72` | `$-1.15` | `$4.83` | **64.97%** | `2.46%` | `7/9` | `2_HIGH_FCF_TURNAROUND · 4_CLUSTER_INSIDER_BUY` |
| [**CRWS**](https://bobmahalo.github.io/Single-Stock-Scan/CRWS.html) | CROWN CRAFTS INC | `$2.21` | $24.03M | `$-1.25` | `$2.00` | `$3.26` | **58.40%** | `1.58%` | `NR/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **ZEO** | Zeo Energy Corp. | `$0.22` | $1.21M | `$0.41` | `$1.65` | `$-0.98` | **57.13%** | `NR` | `4/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND · 4_CLUSTER_INSIDER_BUY` |
| **IMMR** | IMMERSION CORP | `$8.59` | $286.26M | `$3.11` | `$6.97` | `$7.25` | **49.78%** | `0.67%` | `5/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **KODK** | EASTMAN KODAK CO | `$9.85` | $960.38M | `$2.02` | `$-0.18` | `$6.41` | **48.42%** | `14.48%` | `6/9` | `2_HIGH_FCF_TURNAROUND` |
| [**DXC**](https://bobmahalo.github.io/Single-Stock-Scan/DXC.html) | DXC Technology Co | `$14.44` | $2,245.00M | `$-13.47` | `$-25.16` | `$16.27` | **45.88%** | `-10.72%` | `6/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **COLL** | COLLEGIUM PHARMACEUTICAL, IN | `$25.00` | $776.89M | `$-5.16` | `$-38.22` | `$-33.21` | **43.29%** | `-1.69%` | `5/9` | `2_HIGH_FCF_TURNAROUND` |
| **SENEA** | Seneca Foods Corp | `$34.91` | $238.68M | `$-4.54` | `$46.62` | `$117.32` | **38.19%** | `-1.61%` | `NR/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **DK** | Delek US Holdings, Inc. | `$53.96` | $3,270.74M | `$-34.91` | `$-54.27` | `NR` | **36.73%** | `0.94%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| [**UFI**](https://bobmahalo.github.io/Single-Stock-Scan/UFI.html) | UNIFI INC | `$5.14` | $95.55M | `$-3.81` | `$3.31` | `NR` | **36.59%** | `1.24%` | `6/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **PBF** | PBF Energy Inc. | `$58.51` | $7,182.48M | `$-1.12` | `$-8.95` | `$64.81` | **36.55%** | `4.07%` | `3/9` | `2_HIGH_FCF_TURNAROUND` |
| **LCUT** | LIFETIME BRANDS, INC | `$6.55` | $150.55M | `$-8.33` | `$-1.23` | `$3.49` | **33.70%** | `1.45%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| **VSNT** | Versant Media Group, Inc. | `$36.39` | $5,041.40M | `$-13.53` | `$-14.55` | `$-0.65` | **32.53%** | `-3.91%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| **PARR** | PAR PACIFIC HOLDINGS, INC. | `$63.42` | $3,175.88M | `$-2.51` | `$5.56` | `$43.80` | **32.33%** | `-0.43%` | `6/9` | `2_HIGH_FCF_TURNAROUND` |
| **IMXI** | International Money Express, | `$4.89` | $147.77M | `$0.63` | `$0.45` | `$3.18` | **32.26%** | `1.69%` | `NR/9` | `2_HIGH_FCF_TURNAROUND` |
| **DSP** | Viant Technology Inc. | `$9.94` | $210.96M | `$7.64` | `$7.99` | `$3.88` | **31.89%** | `10.66%` | `7/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **TBLA** | Taboola.com Ltd. | `$1.93` | $551.60M | `$-0.09` | `$-0.34` | `$1.31` | **31.71%** | `-6.50%` | `5/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **GDRX** | GoodRx Holdings, Inc. | `$1.97` | $689.61M | `$-0.46` | `$-0.10` | `$0.75` | **31.66%** | `0.65%` | `6/9` | `2_HIGH_FCF_TURNAROUND` |
| **JVA** | COFFEE HOLDING CO INC | `$4.64` | $26.49M | `$-0.21` | `$4.29` | `$5.43` | **30.12%** | `0.00%` | `2/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| [**M**](https://bobmahalo.github.io/Single-Stock-Scan/M.html) | Macy's, Inc. | `$18.33` | $4,750.10M | `$-16.73` | `$-16.93` | `$13.76` | **29.64%** | `-2.53%` | `7/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| [**NRDS**](https://bobmahalo.github.io/Single-Stock-Scan/NRDS.html) | NERDWALLET, INC. | `$7.70` | $498.19M | `$1.03` | `$2.01` | `$3.11` | **29.31%** | `-15.86%` | `8/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **MYPS** | PLAYSTUDIOS, Inc. | `$5.89` | $70.94M | `$7.59` | `$6.29` | `$8.07` | **28.58%** | `-4.18%` | `5/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **HBB** | Hamilton Beach Brands Holdin | `$28.17` | $379.06M | `$2.04` | `$10.43` | `$15.88` | **28.28%** | `-0.38%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| **MBLY** | Mobileye Global Inc. | `$4.52` | $1,140.87M | `$5.09` | `$5.76` | `$9.19` | **27.79%** | `16.85%` | `5/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **MSGM** | Motorsport Games Inc. | `$3.63` | $19.48M | `$0.70` | `$0.47` | `$0.34` | **26.99%** | `-1.67%` | `5/9` | `2_HIGH_FCF_TURNAROUND` |
| **CRI** | CARTERS INC | `$32.34` | $1,186.64M | `$-19.84` | `$-5.42` | `$15.76` | **26.95%** | `0.67%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| **YELP** | YELP INC | `$17.99` | $980.33M | `$0.43` | `$-0.31` | `$4.26` | **26.83%** | `-11.38%` | `7/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **ANDG** | Andersen Group Inc. | `$47.56` | $771.22M | `$-13.11` | `$-7.40` | `$-47.25` | **26.72%** | `NR` | `NR/9` | `2_HIGH_FCF_TURNAROUND` |
| **PMTS** | CPI Card Group Inc. | `$26.24` | $305.23M | `$-21.98` | `$-17.96` | `$-6.75` | **26.65%** | `2.15%` | `4/9` | `2_HIGH_FCF_TURNAROUND · 4_CLUSTER_INSIDER_BUY` |
| **ADT** | ADT Inc. | `$9.96` | $7,276.09M | `$-10.47` | `$-15.53` | `$-8.38` | **26.49%** | `NR` | `7/9` | `2_HIGH_FCF_TURNAROUND` |
| **HCAT** | Health Catalyst, Inc. | `$1.28` | $97.48M | `$0.83` | `$0.54` | `$1.11` | **26.38%** | `7.67%` | `4/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **JILL** | J.Jill, Inc. | `$11.95` | $175.92M | `$-8.65` | `$-10.22` | `$2.21` | **26.27%** | `-2.60%` | `5/9` | `2_HIGH_FCF_TURNAROUND` |
| **AMN** | AMN HEALTHCARE SERVICES INC | `$32.34` | $1,247.12M | `$-13.46` | `$-18.52` | `$-5.65` | **26.22%** | `0.39%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |

## Bucket 3: Cannibal Buybacks (`Bucket_3_Cannibal_Buybacks`)

| Ticker | Company | Price | Market Cap ($M) | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | 1Y Shares % | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **AMCX** | AMC Global Media Inc. | `$8.58` | $359.05M | `$-31.01` | `$-35.26` | `$12.86` | **26.76%** | `-25.64%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **BTMD** | biote Corp. | `$0.64` | $17.55M | `$-4.34` | `$-4.29` | `$-2.72` | **42.22%** | `-25.32%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **IBTA** | Ibotta, Inc. | `$55.23` | $1,289.57M | `$5.34` | `$5.21` | `$10.21` | **6.32%** | `-20.52%` | `4/9` | `3_CANNIBAL_BUYBACKS` |
| **FOUR** | Shift4 Payments, Inc. | `$38.96` | $2,919.82M | `$-57.35` | `$-67.53` | `$-17.16` | **21.37%** | `-20.08%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **PAYC** | Paycom Software, Inc. | `$238.79` | $10,753.86M | `$-13.98` | `$-21.99` | `$13.95` | **6.13%** | `-19.97%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **YEXT** | Yext, Inc. | `$7.19` | $711.66M | `$-1.36` | `$-2.52` | `$-0.76` | **7.44%** | `-19.68%` | `7/9` | `3_CANNIBAL_BUYBACKS` |
| **PRKS** | United Parks & Resorts Inc. | `$32.91` | $1,495.34M | `$-52.10` | `$-64.88` | `$-13.19` | **10.05%** | `-16.71%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **ZD** | ZIFF DAVIS, INC. | `$50.67` | $1,677.29M | `$15.54` | `$8.40` | `$18.25` | **6.47%** | `-16.21%` | `7/9` | `3_CANNIBAL_BUYBACKS` |
| **PINS** | PINTEREST, INC. | `$19.83` | $11,553.99M | `$-2.69` | `$1.18` | `$4.37` | **10.92%** | `-16.11%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| [**NRDS**](https://bobmahalo.github.io/Single-Stock-Scan/NRDS.html) | NERDWALLET, INC. | `$7.70` | $498.19M | `$1.03` | `$2.01` | `$3.11` | **29.31%** | `-15.86%` | `8/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **BFAM** | BRIGHT HORIZONS FAMILY SOLUT | `$46.42` | $2,224.96M | `$-41.52` | `$-50.00` | `$-22.54` | **11.38%** | `-15.25%` | `8/9` | `3_CANNIBAL_BUYBACKS` |
| **DBX** | DROPBOX, INC. | `$35.34` | $7,955.03M | `$-14.49` | `$-16.59` | `$-11.89` | **11.50%** | `-15.09%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **CRM** | Salesforce, Inc. | `$159.24` | $126,755.04M | `$-44.07` | `$-64.87` | `$-36.35` | **11.39%** | `-15.05%` | `7/9` | `3_CANNIBAL_BUYBACKS` |
| **PD** | PagerDuty, Inc. | `$16.01` | $1,249.65M | `$-2.26` | `$-1.33` | `$1.13` | **9.41%** | `-14.95%` | `7/9` | `3_CANNIBAL_BUYBACKS` |
| **DIN** | Dine Brands Global, Inc. | `$35.00` | $430.33M | `$-126.31` | `$-143.12` | `$-86.47` | **12.41%** | `-14.76%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **PGNY** | Progyny, Inc. | `$36.33` | $2,675.24M | `$1.24` | `$2.75` | `$5.35` | **6.71%** | `-14.57%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| [**HOG**](https://bobmahalo.github.io/Single-Stock-Scan/HOG.html) | HARLEY-DAVIDSON, INC. | `$29.19` | $2,947.97M | `$-3.41` | `$2.82` | `$29.39` | **10.58%** | `-14.52%` | `8/9` | `3_CANNIBAL_BUYBACKS · 4_CLUSTER_INSIDER_BUY` |
| **CHTR** | CHARTER COMMUNICATIONS, INC. | `$173.14` | $20,247.76M | `$-922.84` | `$-1,217.90` | `$-160.46` | **19.40%** | `-14.26%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **BILL** | BILL Holdings, Inc. | `$61.84` | $5,311.01M | `$-27.54` | `$6.49` | `$8.80` | **7.79%** | `-14.25%` | `4/9` | `3_CANNIBAL_BUYBACKS` |
| **MIDD** | MIDDLEBY Corp | `$130.55` | $5,686.17M | `$-40.28` | `$-33.88` | `$-18.52` | **6.55%** | `-13.53%` | `4/9` | `3_CANNIBAL_BUYBACKS` |
| **CPRI** | Capri Holdings Ltd | `$14.58` | $1,506.84M | `$-13.35` | `$-19.09` | `$-6.61` | **12.21%** | `-13.26%` | `8/9` | `3_CANNIBAL_BUYBACKS` |
| **IIIV** | i3 Verticals, Inc. | `$19.60` | $582.24M | `$-4.04` | `$-6.13` | `$-5.60` | **9.15%** | `-13.10%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **SMPL** | Simply Good Foods Co | `$12.25` | $1,064.06M | `$-2.50` | `$-1.74` | `$-0.61` | **14.75%** | `-13.01%` | `5/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **CARS** | Cars.com Inc. | `$12.68` | $660.32M | `$-7.58` | `$-6.77` | `$-4.06` | **22.80%** | `-12.94%` | `6/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **ETSY** | ETSY INC | `$73.19` | $6,309.41M | `$-11.15` | `$-14.41` | `$-8.30` | **9.39%** | `-12.66%` | `4/9` | `3_CANNIBAL_BUYBACKS` |
| **TENB** | Tenable Holdings, Inc. | `$53.03` | $5,542.04M | `$-10.76` | `$-9.45` | `$-7.84` | **5.06%** | `-12.43%` | `7/9` | `3_CANNIBAL_BUYBACKS` |
| **AN** | AUTONATION, INC. | `$171.30` | $5,478.78M | `$-30.15` | `$-268.86` | `$-12.65` | **0.42%** | `-12.31%` | `5/9` | `3_CANNIBAL_BUYBACKS · 4_CLUSTER_INSIDER_BUY` |
| **ZG** | ZILLOW GROUP, INC. | `$27.46` | $6,186.88M | `$0.54` | `$3.01` | `$5.11` | **5.06%** | `-12.07%` | `7/9` | `3_CANNIBAL_BUYBACKS` |
| **CROX** | Crocs, Inc. | `$144.56` | $6,610.01M | `$-32.80` | `$-41.73` | `$-8.13` | **11.41%** | `-11.92%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **FCN** | FTI CONSULTING, INC | `$206.19` | $5,619.54M | `$-36.68` | `$-21.74` | `$2.62` | **6.29%** | `-11.73%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **YELP** | YELP INC | `$17.99` | $980.33M | `$0.43` | `$-0.31` | `$4.26` | **26.83%** | `-11.38%` | `7/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **HGV** | Hilton Grand Vacations Inc. | `$38.70` | $2,934.34M | `NR` | `NR` | `$-8.97` | **16.12%** | `-11.36%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| [**PYPL**](https://bobmahalo.github.io/Single-Stock-Scan/PYPL.html) | PayPal Holdings, Inc. | `$54.24` | $45,054.91M | `$-4.77` | `$-1.91` | `$10.25` | **13.98%** | `-11.22%` | `8/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **UTMD** | UTAH MEDICAL PRODUCTS INC | `$69.59` | $198.30M | `$29.74` | `$33.48` | `$37.00` | **5.48%** | `-11.05%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **DVA** | DAVITA INC. | `$162.87` | $10,244.52M | `$-205.04` | `$-200.57` | `$-132.91` | **12.63%** | `-10.91%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| [**DXC**](https://bobmahalo.github.io/Single-Stock-Scan/DXC.html) | DXC Technology Co | `$14.44` | $2,245.00M | `$-13.47` | `$-25.16` | `$16.27` | **45.88%** | `-10.72%` | `6/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **GDDY** | GoDaddy Inc. | `$98.83` | $11,985.58M | `NR` | `NR` | `$-38.78` | **14.55%** | `-10.26%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **CVEO** | Civeo Corp | `$33.28` | $344.01M | `$-19.77` | `$-16.46` | `$6.95` | **8.58%** | `-10.23%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **DHX** | DHI GROUP, INC. | `$4.14` | $175.85M | `$-0.83` | `$-1.66` | `$-1.08` | **12.65%** | `-9.93%` | `4/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| [**ZUMZ**](https://bobmahalo.github.io/Single-Stock-Scan/ZUMZ.html) | Zumiez Inc | `$11.28` | $172.21M | `$-11.38` | `$-3.01` | `$15.87` | **12.32%** | `-9.93%` | `8/9` | `3_CANNIBAL_BUYBACKS` |

## Bucket 4: Cluster & C-Suite Insider Buying (`Bucket_4_Cluster_Insider_Buy`)

| Ticker | Company | Price | Market Cap ($M) | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | 1Y Shares % | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **BRVE** | Braveheart Bio, Inc. | `$39.92` | $3,587.62M | `$1.34` | `$3.81` | `$5.54` | **NR** | `1,765.60%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| [**GME**](https://bobmahalo.github.io/Single-Stock-Scan/GME.html) | GameStop Corp. | `$21.23` | $10,718.71M | `$4.34` | `$4.13` | `$15.14` | **6.91%** | `12.70%` | `6/9` | `4_CLUSTER_INSIDER_BUY` |
| **DPC** | DPC Holdings PLC | `$36.72` | $5,485.71M | `$1.17` | `$1.93` | `$4.42` | **NR** | `32.56%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **SCTX** | Scribe Therapeutics, Inc. | `$13.92` | $263.61M | `$8.81` | `$6.13` | `$6.61` | **NR** | `496.86%` | `NR/9` | `1_NET_CASH_FLOOR · 4_CLUSTER_INSIDER_BUY` |
| **LILA** | Liberty Latin America Ltd. | `$10.10` | $1,966.47M | `$-43.57` | `$-46.82` | `$-13.43` | **NR** | `-6.26%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **COHR** | COHERENT CORP. | `$287.37` | $56,600.01M | `$-13.17` | `$-3.36` | `$34.94` | **-3.24%** | `25.33%` | `6/9` | `4_CLUSTER_INSIDER_BUY` |
| **SMMT** | Summit Therapeutics Inc. | `$23.44` | $18,746.47M | `$0.76` | `$0.67` | `$0.70` | **-2.81%** | `7.43%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **FUN** | Six Flags Entertainment Corp | `$9.14` | $935.11M | `$-47.73` | `$-60.39` | `$-22.78` | **NR** | `0.82%` | `4/9` | `4_CLUSTER_INSIDER_BUY` |
| **CGON** | CG Oncology, Inc. | `$78.57` | $7,017.79M | `$0.21` | `$10.66` | `$10.98` | **-2.70%** | `10.73%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **QNT** | Quantinuum Inc. | `$58.24` | $2,143.63M | `$51.73` | `$49.68` | `$-8.62` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR · 4_CLUSTER_INSIDER_BUY` |
| **RAPP** | Rapport Therapeutics, Inc. | `$24.64` | $1,460.65M | `$6.51` | `$6.41` | `$6.60` | **-8.30%** | `24.38%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **UBER** | Uber Technologies, Inc | `$58.93` | $120,329.05M | `$-4.01` | `$-11.87` | `$7.69` | **8.66%** | `-1.73%` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| **BLSM** | BlossomHill Therapeutics, In | `$13.00` | $413.20M | `$7.08` | `NR` | `$6.64` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR · 4_CLUSTER_INSIDER_BUY` |
| **FBIN** | Fortune Brands Innovations,  | `$45.09` | $5,342.07M | `$-19.94` | `$-15.91` | `NR` | **10.38%** | `-1.38%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **AMR** | Alpha Metallurgical Resource | `$132.00` | $1,671.39M | `$25.13` | `$7.16` | `$114.49` | **NR** | `-1.52%` | `4/9` | `4_CLUSTER_INSIDER_BUY` |
| **ANGX** | Angel Studios, Inc. | `$4.51` | $853.95M | `$-0.18` | `$-0.90` | `NR` | **NR** | `20.76%` | `4/9` | `4_CLUSTER_INSIDER_BUY` |
| **PMTS** | CPI Card Group Inc. | `$26.24` | $305.23M | `$-21.98` | `$-17.96` | `$-6.75` | **26.65%** | `2.15%` | `4/9` | `2_HIGH_FCF_TURNAROUND · 4_CLUSTER_INSIDER_BUY` |
| **JUSH** | Jushi Holdings Inc. | `NR` | NR | `$-1.11` | `$-2.53` | `$-1.37` | **NR** | `1.53%` | `3/9` | `4_CLUSTER_INSIDER_BUY` |
| **CTEV** | Claritev Corp | `$19.79` | $337.91M | `$-276.41` | `$-280.77` | `$-256.48` | **-8.23%** | `3.32%` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| **CDNL** | Cardinal Infrastructure Grou | `$6.05` | $124.61M | `NR` | `NR` | `$1.53` | **-9.45%** | `NR` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **BSX** | BOSTON SCIENTIFIC CORP | `$45.34` | $65,719.12M | `$-8.20` | `$-7.88` | `$0.02` | **5.07%** | `-2.22%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **GLOO** | Gloo Holdings, Inc. | `$2.19` | $199.98M | `$-0.25` | `$-0.46` | `$-0.14` | **-32.09%** | `1,002.53%` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| **LWAY** | Lifeway Foods, Inc. | `$19.30` | $291.59M | `$-0.38` | `$-0.08` | `$4.52` | **-12.09%** | `-0.79%` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| **APLD** | Applied Digital Corp. | `$11.58` | $3,501.64M | `$-11.53` | `$-12.65` | `$5.12` | **NR** | `8.12%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| [**APTV**](https://bobmahalo.github.io/Single-Stock-Scan/APTV.html) | Aptiv PLC | `$36.20` | $7,327.97M | `$-24.82` | `$-15.92` | `$15.01` | **5.36%** | `-6.32%` | `8/9` | `3_CANNIBAL_BUYBACKS · 4_CLUSTER_INSIDER_BUY` |
| **ACDC** | ProFrac Holding Corp. | `$3.27` | $594.63M | `$-5.48` | `$-6.42` | `$0.71` | **-2.67%** | `0.69%` | `3/9` | `4_CLUSTER_INSIDER_BUY` |
| **TENX** | TENAX THERAPEUTICS, INC. | `$1.09` | $49.63M | `NR` | `$2.39` | `$2.39` | **NR** | `34.50%` | `NR/9` | `1_NET_CASH_FLOOR · 4_CLUSTER_INSIDER_BUY` |
| **INBX** | Inhibrx Biosciences, Inc. | `$76.77` | $1,133.82M | `$-5.55` | `$-6.72` | `$-5.81` | **-11.70%** | `1.55%` | `2/9` | `4_CLUSTER_INSIDER_BUY` |
| **GPUS** | Hyperscale Data, Inc. | `$0.12` | $19.48M | `$-0.04` | `$-1.04` | `$0.60` | **-647.35%** | `1,865.90%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| [**NKE**](https://bobmahalo.github.io/Single-Stock-Scan/NKE.html) | NIKE, Inc. | `$34.16` | $50,700.27M | `$-2.81` | `$0.74` | `$9.92` | **4.15%** | `0.35%` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| **USAR** | USA Rare Earth, Inc. | `$4.95` | $1,417.40M | `$2.73` | `$-3.17` | `NR` | **NR** | `179.12%` | `3/9` | `4_CLUSTER_INSIDER_BUY` |
| **LOGC** | ContextLogic Holdings Inc. | `NR` | NR | `$-4.42` | `$-4.36` | `$-5.26` | **NR** | `23,867.00%` | `2/9` | `4_CLUSTER_INSIDER_BUY` |
| **DKS** | DICK'S SPORTING GOODS, INC. | `$128.32` | $11,058.10M | `$-65.10` | `$27.27` | `$38.06` | **3.37%** | `-1.08%` | `3/9` | `4_CLUSTER_INSIDER_BUY` |
| **HUBS** | HUBSPOT INC | `$162.56` | $7,938.86M | `$18.37` | `$4.63` | `$26.61` | **10.61%** | `-6.77%` | `6/9` | `3_CANNIBAL_BUYBACKS · 4_CLUSTER_INSIDER_BUY` |
| **EQPT** | EquipmentShare.com Inc | `$18.13` | $4,097.38M | `$-20.63` | `$-17.15` | `$5.53` | **NR** | `193.51%` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| **CSQR** | Csquare, Inc. | `$16.75` | $2,791.12M | `$-24.84` | `$-28.83` | `$-1.18` | **NR** | `NR` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **MTDR** | Matador Resources Co | `$42.66` | $5,279.08M | `$-13.99` | `$-56.76` | `$46.32` | **NR** | `-0.42%` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| **TTMI** | TTM TECHNOLOGIES INC | `$74.09` | $7,807.27M | `$-8.35` | `$-5.30` | `$11.10` | **0.19%** | `1.98%` | `7/9` | `4_CLUSTER_INSIDER_BUY` |
| **MP** | MP Materials Corp. / DE | `$33.20` | $5,918.50M | `$-3.89` | `$1.30` | `$10.90` | **-9.08%** | `0.59%` | `3/9` | `4_CLUSTER_INSIDER_BUY` |
| **MOBI** | Mobia Medical, Inc. | `$18.68` | $622.57M | `$4.57` | `$4.65` | `$4.74` | **-9.60%** | `3,849.66%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |

## Deep Tangible Book Discount (`TBV >= 80%` of Price — `186` Non-Cash-Floor Qualifiers)

| Ticker | Company | Price | Market Cap ($M) | TBV/Price % | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **EONR** | EON Resources Inc. | `$0.21` | $11.72M | **452.29%** | `$-0.16` | `$-0.74` | `$0.95` | `NR` | `1/9` | `—` |
| **PSEC** | PROSPECT CAPITAL CORP | `$1.20` | $668.39M | **430.15%** | `NR` | `NR` | `$5.16` | `NR` | `NR/9` | `—` |
| **TTGT** | TechTarget, Inc. | `$1.62` | $117.92M | **415.93%** | `$0.34` | `$-2.70` | `$6.74` | `6.49%` | `5/9` | `—` |
| **MBIO** | MUSTANG BIO, INC. | `$0.24` | $1.59M | **415.01%** | `$2.12` | `$1.41` | `$0.98` | `NR` | `NR/9` | `—` |
| **SGA** | SAGA COMMUNICATIONS INC | `$5.67` | $36.02M | **388.68%** | `$2.89` | `$-0.17` | `$22.04` | `-13.40%` | `NR/9` | `—` |
| **AWX** | AVALON HOLDINGS CORP | `$2.83` | $11.04M | **368.71%** | `$-5.89` | `$-7.57` | `$10.43` | `17.29%` | `5/9` | `—` |
| **AMPY** | Amplify Energy Corp. | `$3.29` | $131.60M | **317.79%** | `$0.11` | `$-2.63` | `$10.46` | `NR` | `7/9` | `—` |
| **GWAV** | Greenwave Technology Solutio | `$1.70` | $5.07M | **314.29%** | `NR` | `NR` | `$5.34` | `NR` | `3/9` | `—` |
| **AMS** | AMERICAN SHARED HOSPITAL SER | `$1.02` | $6.81M | **312.33%** | `$0.44` | `$-1.32` | `$3.19` | `NR` | `5/9` | `—` |
| **ICMB** | Investcorp Credit Management | `$0.97` | $14.04M | **310.83%** | `NR` | `NR` | `$3.02` | `NR` | `NR/9` | `—` |
| **TLRY** | Tilray Brands, Inc. | `$1.84` | $271.93M | **304.69%** | `$0.34` | `$0.58` | `$5.61` | `NR` | `3/9` | `4_CLUSTER_INSIDER_BUY` |
| **REI** | RING ENERGY, INC. | `$0.96` | $250.74M | **294.85%** | `$-0.00` | `$-1.96` | `$2.84` | `NR` | `4/9` | `4_CLUSTER_INSIDER_BUY` |
| **CLW** | Clearwater Paper Corp | `$17.36` | $280.22M | **282.67%** | `$-35.73` | `$-14.60` | `$49.07` | `20.27%` | `6/9` | `4_CLUSTER_INSIDER_BUY` |
| **CION** | CION Investment Corp | `$5.01` | $246.51M | **263.47%** | `NR` | `NR` | `$13.20` | `NR` | `NR/9` | `—` |
| **TPVG** | TriplePoint Venture Growth B | `$3.20` | $130.70M | **260.08%** | `NR` | `NR` | `$8.32` | `NR` | `NR/9` | `—` |
| **BCIC** | BCP Investment Corp | `$5.11` | $63.31M | **256.94%** | `NR` | `NR` | `$13.13` | `NR` | `NR/9` | `—` |
| **PNNT** | PENNANTPARK INVESTMENT CORP | `$2.63` | $171.73M | **241.54%** | `NR` | `NR` | `$6.35` | `NR` | `NR/9` | `—` |
| **HFFG** | HF Foods Group Inc. | `$1.43` | $79.51M | **237.46%** | `NR` | `NR` | `$3.40` | `17.46%` | `4/9` | `—` |
| [**LOVE**](https://bobmahalo.github.io/Single-Stock-Scan/LOVE.html) | Lovesac Co | `$5.65` | $80.24M | **236.28%** | `$-11.59` | `$-8.48` | `$13.35` | `20.99%` | `6/9` | `4_CLUSTER_INSIDER_BUY` |
| **AFCG** | Advanced Flower Capital Inc. | `$3.65` | $81.77M | **234.26%** | `NR` | `NR` | `$8.55` | `NR` | `NR/9` | `—` |
| **HOV** | HOVNANIAN ENTERPRISES INC | `$54.97` | $352.47M | **232.27%** | `NR` | `NR` | `$127.68` | `56.11%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **OFS** | OFS Capital Corp | `$3.35` | $44.88M | **220.19%** | `NR` | `NR` | `$7.38` | `NR` | `NR/9` | `—` |
| **SCM** | Stellus Capital Investment C | `$5.74` | $161.75M | **215.97%** | `NR` | `NR` | `$12.40` | `NR` | `NR/9` | `—` |
| **CLNE** | Clean Energy Fuels Corp. | `$1.17` | $257.98M | **213.55%** | `$-0.75` | `$-0.62` | `$2.50` | `17.36%` | `4/9` | `2_HIGH_FCF_TURNAROUND · 4_CLUSTER_INSIDER_BUY` |
| **AVXL** | ANAVEX LIFE SCIENCES CORP. | `$0.58` | $53.63M | **209.65%** | `NR` | `NR` | `$1.21` | `NR` | `NR/9` | `—` |
| **GTIM** | Good Times Restaurants Inc. | `$1.33` | $14.06M | **207.28%** | `NR` | `NR` | `$2.76` | `15.65%` | `NR/9` | `—` |
| **NC** | NACCO INDUSTRIES INC | `$29.28` | $221.03M | **201.50%** | `$-8.81` | `$-0.50` | `$59.00` | `NR` | `5/9` | `—` |
| **NUS** | NU SKIN ENTERPRISES, INC. | `$5.18` | $252.15M | **200.81%** | `$-2.14` | `$-1.26` | `$10.40` | `-10.41%` | `7/9` | `—` |
| **ASIX** | AdvanSix Inc. | `$12.90` | $348.41M | **198.45%** | `$-14.37` | `$-16.92` | `$25.60` | `1.11%` | `NR/9` | `—` |
| **PFX** | PhenixFIN Corp | `$43.74` | $83.99M | **197.02%** | `NR` | `NR` | `$86.17` | `NR` | `NR/9` | `—` |
| [**GCO**](https://bobmahalo.github.io/Single-Stock-Scan/GCO.html) | GENESCO INC | `$26.07` | $280.72M | **196.47%** | `$-60.27` | `$-30.88` | `$51.22` | `10.29%` | `7/9` | `3_CANNIBAL_BUYBACKS · 4_CLUSTER_INSIDER_BUY` |
| **BKV** | BKV Corp | `$10.59` | $1,143.63M | **194.77%** | `$-12.84` | `$-15.87` | `$20.63` | `3.62%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **SHOE** | SHOE STATION GROUP INC | `$12.24` | $323.66M | **188.70%** | `$-9.38` | `$3.79` | `$23.10` | `14.17%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **INR** | INFINITY NATURAL RESOURCES,  | `$10.60` | $206.02M | **188.41%** | `$-26.49` | `$-33.27` | `$19.97` | `NR` | `7/9` | `4_CLUSTER_INSIDER_BUY` |
| **HPK** | HighPeak Energy, Inc. | `$6.30` | $797.20M | **187.70%** | `$-8.25` | `$-10.85` | `$11.82` | `NR` | `4/9` | `—` |
| **HRZN** | Horizon Technology Finance C | `$3.02` | $196.71M | **184.10%** | `NR` | `NR` | `$5.56` | `NR` | `NR/9` | `—` |
| **CCAP** | Crescent Capital BDC, Inc. | `$9.67` | $356.30M | **183.25%** | `NR` | `NR` | `$17.72` | `NR` | `NR/9` | `—` |
| **RVII** | Robinhood Ventures Fund II | `$12.74` | $115.51M | **182.18%** | `NR` | `NR` | `$23.21` | `NR` | `NR/9` | `—` |
| **FSK** | FS KKR Capital Corp | `$10.13` | $2,755.22M | **181.44%** | `NR` | `NR` | `$18.38` | `NR` | `NR/9` | `—` |
| **NMFC** | New Mountain Finance Corp | `$6.03` | $569.55M | **176.99%** | `NR` | `NR` | `$10.67` | `NR` | `NR/9` | `—` |

---

<details markdown="1">
<summary><b>📖 Open SEC Data Lake Methodology, `68`-Column Schema Dictionary & Forensic Formulas (Click to Expand)</b></summary>

### 1. Why a Normalized SEC XBRL Data Lake?
Publicly traded U.S. companies file quarterly (`10-Q`) and annual (`10-K`) financial statements with the SEC using XBRL (`us-gaap` taxonomy). Because different CPA firms use different XBRL tags for identical economic concepts, raw SEC queries frequently return blank cells (`NR`). Our ingestion layer maps ranked tag hierarchies and derived accounting identities ([`xbrl_aliases.yaml`](https://bobmahalo.github.io/morning-briefing/data/xbrl_aliases.yaml)) across **`5,309` active `10-K`/`10-Q` SEC filers** (`3,885` operating companies + `1,424` Financials/REITs), computes discrete Q4 values ($\text{FY} - \text{YTD}_3$), applies 1,000x share-unit scaling guards, and exports **`68` standardized columns**.

### 2. Schema Separation: Un-Opinionated Building Blocks vs. Strategy Buckets

| Column Group | Column Names / Examples | Intended Use Case |
| :--- | :--- | :--- |
| **Identity & Classification (`Cols 1–8`)** | `Ticker`, `CIK`, `Company_Name`, `Exchange`, `SIC_Code`, `SIC_Description`, `Is_Financial_Or_REIT`, `Latest_Period_End` | Universe filtering, sector/SIC peer benchmarking, and filing freshness checks. |
| **Market Pricing & Enterprise Scale (`Cols 9–13`)** | `Share_Price`, `Google_Sheets_Live_Price_Formula`, `Shares_Outstanding_M`, `Market_Cap_M`, `Enterprise_Value_M` | Live valuation multiples and Google Sheets integration. |
| **Per-Share Liquidation Floors & Yields (`Cols 14–24`)** | `Net_Cash_Ex_Debt_Per_Share`, `Graham_NCAV_Per_Share`, `Tangible_Book_Per_Share`, `FCF_Per_Share_TTM`, `FCF_to_Price_Yield_Pct`, `EBIT_to_EV_Yield_Pct` | Downside floor anchoring and inverted yield ranking (avoids negative-denominator P/E distortion). |
| **Raw TTM Flow & Balance Sheet Totals (`Cols 25–39`)** | `Revenue_TTM_M`, `Operating_Income_TTM_M`, `Net_Income_TTM_M`, `Operating_Cash_Flow_TTM_M`, `Free_Cash_Flow_TTM_M`, `Total_Cash_M`, `Total_Debt_M`, `Total_Liabilities_M`, `Stock_Buybacks_TTM_M`, `Stock_Issued_TTM_M`, `Dividends_Paid_TTM_M` | Raw dollar building blocks ($M) so external quants can construct any custom formula without re-parsing SEC filings. |
| **Efficiency, Growth & Share Dilution (`Cols 40–50`)** | `Gross_Margin_TTM_Pct`, `Operating_Margin_TTM_Pct`, `ROIC_TTM_Pct`, `ROIC_5Y_Median_Pct`, `Current_Ratio`, `Revenue_5Y_CAGR_Pct`, `Share_Count_1Y_Change_Pct`, `Share_Count_5Y_CAGR_Pct`, `Shareholder_Yield_Pct` | Quality compounder screening, capital allocation audits, and cannibal buyback tracking. |
| **Forensic Accounting & Insider Flow (`Cols 51–60`)** | `Piotroski_F_Score`, `Altman_Z_Score`, `Altman_Zone`, `Beneish_M_Score`, `SBC_Pct_OCF_TTM`, `Insider_Open_Market_Buys_12M`, `Insider_C_Suite_Buyers_12M`, `Insider_Net_Buy_USD_12M` | Solvency verification, earnings manipulation screening, and OpenInsider Form 4 cluster tracking. |
| **Optional Strategy Sieves (`Cols 61–68`)** | `Is_Dilution_Vampire` (`498` flagged), `Bucket_1_Net_Cash_Floor` (`155`), `Bucket_2_High_FCF_Turnaround` (`125`), `Bucket_3_Cannibal_Buybacks` (`300`), `Bucket_4_Cluster_Insider_Buy` (`278`), `Buckets_Count` | Optional deep-value hunting buckets feeding our `27`-stock Stage 1 Convergence Shortlist. |

### 3. Core Mathematical & Forensic Formulas

| Metric | Exact Mathematical Formula | Institutional Interpretation |
| :--- | :--- | :--- |
| **Net Cash (Ex-Debt) / Share** | $$\frac{\text{Cash \& ST Investments} - \text{Total Debt}}{N_{\text{diluted}}}$$ | Hard net cash cushion per share after extinguishing 100% of funded debt. |
| **Graham NCAV / Share** | $$\frac{\text{Current Assets} - \text{Total Liabilities} - \text{Preferred Stock}}{N_{\text{diluted}}}$$ | Benjamin Graham Net-Net liquidation floor (strict arbitrage requires $P \le 0.67 \times \text{NCAV}$). |
| **Tangible Book Value (TBV) / Share** | $$\frac{\text{Stockholders' Equity} - \text{Goodwill} - \text{Intangibles}}{N_{\text{diluted}}}$$ | Physical net worth per share stripping out M&A accounting goodwill. |
| **Altman Z-Score (5-Factor)** | $$Z = 1.2 X_1 + 1.4 X_2 + 3.3 X_3 + 0.6 X_4 + 0.999 X_5$$ | Solvency index across Operating Universe (`> 2.99` Safe, `1.81–2.99` Grey, `< 1.81` Distress). |
| **Period-Locked Flows & CapEx Guard** | $\text{FCF}_t = \text{OCF}_t - \text{CapEx}_t \le \text{OCF}_t$ (same column `TTM` or `FY`) | Zero stale-FY backfill onto active TTM rows; fails closed (`FCF = NR`) on missing or negative same-period CapEx. |
| **Bucket 1 vs. Deep TBV Split** | `Bucket_1`: Net Cash `>= 50%` (`NCAV > 0`) or NCAV `>= 50%`; Deep TBV (`>= 80%`) tracked separately | Keeps leveraged asset discounts out of liquid cash floors while surfacing `186` Deep TBV names separately. |
| **Step A Dilution Quarantine** | (`FCF < 0` & `1Y Shares > +15%` or `Stock_Issued >= 10% MCap` or `< 4Q` runway) or (`OCF < 0` & `Beneish M > -1.78`) | Quarantines `498` chronic equity diluters (`Is_Dilution_Vampire = True`). |

</details>
