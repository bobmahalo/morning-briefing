# 🗄️ Open SEC XBRL Data Lake & Wide-Net Market Scanner
**Generated:** 2027-01-02 00:26 UTC | **Coverage:** `5,312` Active `10-K`/`10-Q` SEC Filers (`3,886` Operating + `1,426` Fin/REIT · `68` Normalized Columns) | **Quotes:** `2027-01-01 20:06:09 UTC` (`Fresh`)

[☕ Daily Morning Briefing](https://bobmahalo.github.io/morning-briefing/) | [🗂️ Single Stock Directory](https://bobmahalo.github.io/Single-Stock-Scan/) | [🗄️ Open SEC Data Lake](https://bobmahalo.github.io/morning-briefing/DATA_LAKE.html)

> **🏛️ True Stock Ownership & Custody Education:** Holding shares in broker "Street Name" means you only hold a beneficial entitlement while Cede & Co. holds legal title. Learn how Direct Registration (DRS) protects your shares from broker insolvency and short-lending at **[WhyDRS.org](https://www.whydrs.org)** ([Advocacy](https://www.whydrs.org/advocacy) | [Free Resources](https://www.whydrs.org/free-resources)).

> **Disclaimer:** *This report and open dataset are for educational and informational purposes only and do not constitute financial advice. The author is not a licensed financial advisor. All investments carry risk, and you should conduct your own due diligence before making any financial decisions.*

## 1. Centralized SEC XBRL Data Lake (Direct Download & Query Endpoints)

Instead of burning paid API tokens querying slow-moving quarterly balance sheets one ticker at a time, this repository compiles the SEC EDGAR nightly bulk archives (`companyfacts.zip` + `submissions.zip`, `~2.8 GB` raw XBRL) through a deterministic CPA tag-fallback normalizer into a compact **`~2.6 MB`** dataset covering **`5,312` `10-K`/`10-Q` companies** across **`68` columns**. `SIC 6000–6799` Financials & REITs are retained in the master table (`Is_Financial_Or_REIT = True`) while excluded from operating Hunting Buckets and Stage 1 (alongside stale or deregistered/regime-shifted filers) and surfaced separately in `Financial_REIT_Signals.csv` (`260` pinned signals). Updated every weekend.

| Dataset Artifact | Scope & Row Count | Format | Direct Download / Query Link | Raw GitHub Endpoint (For Scripts & Bots) |
| :--- | :--- | :---: | :---: | :---: |
| **Master Universe (All Scanned Filers)** | `5,312` rows × `68` cols | `CSV` | [📥 Download CSV](https://bobmahalo.github.io/morning-briefing/data/Master_Universe_All_Stocks.csv) | [`raw/.../Master_Universe_All_Stocks.csv`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/Master_Universe_All_Stocks.csv) |
| **Master Universe SQLite Database** | `5,312` rows (`master_universe` table) | `SQLite3` | [📥 Download SQLite](https://bobmahalo.github.io/morning-briefing/data/master_universe.sqlite) | [`raw/.../master_universe.sqlite`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/master_universe.sqlite) |
| **Non-Dilutive Operating Hunting Buckets** | `713` fresh operating rows (`>= 1` bucket, non-Fin/REIT) | `CSV` | [📥 Download CSV](https://bobmahalo.github.io/morning-briefing/data/Hunting_Buckets_Sub5_and_DeepValue.csv) | [`raw/.../Hunting_Buckets_Sub5_and_DeepValue.csv`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/Hunting_Buckets_Sub5_and_DeepValue.csv) |
| **Stage 1 Forensic Convergence Shortlist** | `25` fresh operating multi-bucket survivors | `CSV` | [📥 Download CSV](https://bobmahalo.github.io/morning-briefing/data/Stage1_Convergence_Shortlist.csv) | [`raw/.../Stage1_Convergence_Shortlist.csv`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/Stage1_Convergence_Shortlist.csv) |
| **Financials & REITs Pinned Signals** | `260` fresh `SIC 6000–6799` buyback/insider signals | `CSV` | [📥 Download CSV](https://bobmahalo.github.io/morning-briefing/data/Financial_REIT_Signals.csv) | [`raw/.../Financial_REIT_Signals.csv`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/Financial_REIT_Signals.csv) |
| **CPA XBRL Tag Fallback Dictionary** | Ranked `us-gaap` aliases & derived identities | `YAML` | [📥 View YAML](https://bobmahalo.github.io/morning-briefing/data/xbrl_aliases.yaml) | [`raw/.../xbrl_aliases.yaml`](https://raw.githubusercontent.com/bobmahalo/morning-briefing/main/data/xbrl_aliases.yaml) |

<details markdown="1">
<summary>⚡ <b>Quick-Start Code Snippets: Query All `5,312` Stocks in 1 Line (Python, SQLite, Google Sheets — Zero API Tokens)</b></summary>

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
> Every weekend, the bulk scanner rebuilds all `5,312` rows from scratch out of the SEC EDGAR bulk archives. If a contributor manually edits a CSV, the next weekend refresh will overwrite it—and manual CSV edits cannot be audited for lookahead bias or unit errors.

| Contribution Type | Where It Lives in the Pipeline | How to Propose an Upgrade | Community Benefit |
| :--- | :--- | :--- | :--- |
| **1. Missing CPA XBRL Tag Fallback** | [`xbrl_aliases.yaml`](https://bobmahalo.github.io/morning-briefing/data/xbrl_aliases.yaml) | Identify a ticker where a standard GAAP line item shows `NR` due to an unusual CPA taxonomy tag and submit the `us-gaap:TagName` rank order. | Eliminates blank cells across all filers using that accounting convention. |
| **2. New Un-Opinionated Fundamental Column** | `models/wide_net_scoreboard.py` | Propose a deterministic accounting ratio or balance-sheet metric built from SEC `10-K`/`10-Q` line items (e.g., Interest Coverage, Cash Conversion Cycle, Gross Profitability). | Once verified by `pytest`, our weekend engine compiles and hosts your column across all `5,312` stocks automatically every week. |
| **3. Custom Strategy Sieve / Factor Idea** | Community Discussion / PR | Use Columns `1–60` (pure fundamentals & forensics) to test your own risk-tolerance rules, then share high-signal mathematical sieves for review. | Shared alpha discovery without duplicating `2.8 GB` SEC data pulls. |

</details>

---

## 2. Wide-Net Market Scanner: Universe Health & 4 Hunting Buckets

- **Total SEC `10-K`/`10-Q` Filers Scanned:** `5,312` (`3,886` Operating + `1,426` `SIC 6000–6799` Fin/REIT) — Operating breakdown: `3,414` non-dilutive + `472` quarantined by Step A Dilution Sieve (`498` total flagged across full lake)
- **Companies with Live Exchange Price:** `4,326` (`1,147` trading at `<= $5.00/sh`)
- **Stage 1 Multi-Bucket Forensic Survivors:** `25` companies passing all binary solvency, dilution, and F-Score gates

### Summary of the 4 Hunting Buckets

| Hunting Bucket | Total Qualifiers | Sub-$5.00 (`<= $5`) | `$5.01 - $20.00` | `> $20.00` |
| :--- | ---: | ---: | ---: | ---: |
| **1. Net Cash Floor / Graham NCAV (`Bucket_1_Net_Cash_Floor`)** | **156** | `89` | `55` | `12` |
| **2. High-FCF Deep Value Turnaround (`Bucket_2_High_FCF_Turnaround`)** | **122** | `29` | `44` | `49` |
| **3. Cannibal Share Buybacks (`Bucket_3_Cannibal_Buybacks`)** | **298** | `9` | `48` | `241` |
| **4. C-Suite / Cluster Insider Buying (`Bucket_4_Cluster_Insider_Buy`)** | **288** | `122` | `78` | `81` |
| **Supplemental: Deep Tangible Book Discount (`TBV >= 80%`, Ex-Bucket 1)** | **181** | `40` | `84` | `57` |

## Bucket 1: Net Cash Floor & Graham NCAV (`Bucket_1_Net_Cash_Floor`)

| Ticker | Company | Price | Market Cap ($M) | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | 1Y Shares % | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **WETH** | Wetouch Technology Inc. | `$0.77` | $34.14M | `$3.81` | `$3.97` | `$4.32` | **NR** | `272.29%` | `5/9` | `1_NET_CASH_FLOOR` |
| **KLRS** | Kalaris Therapeutics, Inc. | `$0.89` | $21.19M | `$3.42` | `$1.83` | `$1.99` | **NR** | `27.28%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **ENSC** | Ensysce Biosciences, Inc. | `$0.42` | $8.09M | `$1.52` | `$1.39` | `$1.41` | **NR** | `449.43%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **PLRX** | PLIANT THERAPEUTICS, INC. | `$0.52` | $32.53M | `$1.83` | `$1.63` | `$2.04` | **-205.34%** | `0.88%` | `2/9` | `1_NET_CASH_FLOOR` |
| **CTNT** | CHEETAH NET SUPPLY CHAIN SER | `$1.48` | $3.95M | `$4.83` | `$32.40` | `$32.67` | **NR** | `66.91%` | `4/9` | `1_NET_CASH_FLOOR` |
| **MRLN** | Merlin, Inc. | `$0.56` | $57.45M | `$1.54` | `$1.21` | `$-0.25` | **NR** | `45.22%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **AVZO** | Avenzo Therapeutics, Inc. | `$6.40` | $34.46M | `$16.85` | `$16.99` | `$17.14` | **NR** | `1.47%` | `4/9` | `1_NET_CASH_FLOOR` |
| **MSAI** | MultiSensor AI Holdings, Inc | `$3.55` | $7.87M | `$9.15` | `$10.17` | `$12.05` | **NR** | `155.76%` | `3/9` | `1_NET_CASH_FLOOR` |
| **AIFA** | All In FutureTech Alliance,  | `$2.48` | $15.92M | `$6.15` | `$3.08` | `$4.26` | **NR** | `-1.52%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **PHUN** | Phunware, Inc. | `$1.76` | $36.39M | `$4.17` | `$3.94` | `$3.96` | **NR** | `2.42%` | `2/9` | `1_NET_CASH_FLOOR` |
| **PEW** | GrabAGun Digital Holdings In | `$1.35` | $39.95M | `$2.99` | `$2.84` | `$3.38` | **-45.80%** | `-1.41%` | `3/9` | `1_NET_CASH_FLOOR` |
| **IMA** | ImageneBio, Inc. | `$3.09` | $38.49M | `$6.71` | `$9.33` | `$10.29` | **NR** | `11.40%` | `3/9` | `1_NET_CASH_FLOOR` |
| **BCYC** | BICYCLE THERAPEUTICS PLC | `$3.13` | $219.04M | `$6.52` | `$6.80` | `$7.22` | **-80.82%** | `0.98%` | `1/9` | `1_NET_CASH_FLOOR` |
| **FBIO** | Fortress Biotech, Inc. | `$1.73` | $58.38M | `$3.58` | `$3.18` | `$4.74` | **NR** | `1.95%` | `4/9` | `1_NET_CASH_FLOOR · 4_CLUSTER_INSIDER_BUY` |
| **XLO** | Xilio Therapeutics, Inc. | `$8.21` | $58.00M | `$16.45` | `$8.48` | `$9.66` | **-99.36%** | `-86.54%` | `5/9` | `1_NET_CASH_FLOOR` |
| **INVE** | INVE Technologies, Inc. | `$2.03` | $48.43M | `$3.60` | `$3.38` | `$5.49` | **NR** | `0.44%` | `3/9` | `1_NET_CASH_FLOOR` |
| **RNA** | Atrium Therapeutics, Inc. | `$6.31` | $136.12M | `$10.73` | `$9.23` | `$9.50` | **-45.66%** | `-0.40%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **ZEO** | Zeo Energy Corp. | `$0.24` | $1.33M | `$0.41` | `$1.65` | `$-0.98` | **52.13%** | `NR` | `4/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND · 4_CLUSTER_INSIDER_BUY` |
| **JAGU** | Jaguar Uranium Corp. | `$0.55` | $11.05M | `$0.88` | `$0.80` | `$1.20` | **NR** | `123.53%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **JANX** | Janux Therapeutics, Inc. | `$9.61` | $587.97M | `$15.12` | `$14.50` | `$14.90` | **-9.21%** | `1.72%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **SCYX** | SCYNEXIS INC | `$2.94` | $29.26M | `$4.56` | `$4.16` | `$5.93` | **NR** | `89.87%` | `4/9` | `1_NET_CASH_FLOOR` |
| **EDSA** | Edesa Biotech, Inc. | `$2.55` | $21.25M | `$3.84` | `$3.56` | `$3.79` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR` |
| **YARW** | Yarrow Bioscience, Inc. | `$12.18` | $185.56M | `$17.97` | `$17.55` | `$17.56` | **NR** | `-8.58%` | `1/9` | `1_NET_CASH_FLOOR` |
| **SGLY** | Compower Ltd. | `$6.06` | $33.94M | `$8.73` | `$8.02` | `$8.22` | **NR** | `-23.22%` | `1/9` | `1_NET_CASH_FLOOR` |
| **CLYD** | Clywedog Therapeutics Holdin | `$7.58` | $27.43M | `$10.86` | `$9.14` | `$10.62` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR` |
| **NNDM** | Nano Dimension Ltd. | `$1.11` | $220.04M | `$1.56` | `$1.98` | `$2.78` | **NR** | `-4.32%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **FCEL** | FUELCELL ENERGY INC | `$5.52` | $442.41M | `$7.57` | `$6.38` | `$11.55` | **NR** | `67.89%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **NNE** | Nano Nuclear Energy Inc. | `$7.74` | $417.81M | `$10.38` | `$10.35` | `$11.00` | **NR** | `36.84%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **MNOV** | MEDICINOVA INC | `$0.43` | $21.80M | `$0.56` | `$0.51` | `$0.61` | **-44.96%** | `4.46%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **CABR** | Caring Brands, Inc. | `$0.51` | $5.86M | `$0.66` | `$0.68` | `$0.46` | **NR** | `-16.26%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **EROC** | ERock, Inc. | `$8.18` | $394.06M | `$10.61` | `$2.11` | `NR` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR` |
| **MYPS** | PLAYSTUDIOS, Inc. | `$5.99` | $72.14M | `$7.59` | `$6.29` | `$8.07` | **28.10%** | `-4.18%` | `5/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **MED** | MEDIFAST INC | `$10.76` | $120.32M | `$13.58` | `$12.74` | `$16.12` | **-3.22%** | `1.74%` | `4/9` | `1_NET_CASH_FLOOR` |
| **DUKR** | DUKE Robotics Corp. | `$1.50` | $5.14M | `$1.84` | `$1.68` | `$1.75` | **NR** | `56.08%` | `4/9` | `1_NET_CASH_FLOOR` |
| [**KROS**](https://bobmahalo.github.io/Single-Stock-Scan/KROS.html) | Keros Therapeutics, Inc. | `$10.53` | $206.64M | `$12.45` | `$13.22` | `$14.22` | **-23.36%** | `-35.59%` | `6/9` | `1_NET_CASH_FLOOR` |
| **ALDX** | Aldeyra Therapeutics, Inc. | `$0.99` | $59.88M | `$1.15` | `$0.58` | `$0.58` | **NR** | `0.32%` | `NR/9` | `1_NET_CASH_FLOOR · 4_CLUSTER_INSIDER_BUY` |
| **NB** | NIOCORP DEVELOPMENTS LTD | `$2.42` | $354.46M | `$2.75` | `$2.59` | `$2.93` | **NR** | `99.89%` | `NR/9` | `1_NET_CASH_FLOOR` |
| **MBLY** | Mobileye Global Inc. | `$4.58` | $1,157.27M | `$5.09` | `$5.76` | `$9.19` | **27.39%** | `16.85%` | `5/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **QTTB** | Q32 Bio Inc. | `$8.60` | $257.35M | `$9.51` | `$9.41` | `$9.61` | **NR** | `143.20%` | `3/9` | `1_NET_CASH_FLOOR` |
| **ELOX** | Eloxx Pharmaceuticals, Inc. | `$12.86` | $52.53M | `$13.77` | `$10.05` | `$10.05` | **NR** | `1,787.34%` | `2/9` | `1_NET_CASH_FLOOR` |

## Bucket 2: High-FCF Deep Value Turnarounds (`Bucket_2_High_FCF_Turnaround`)

| Ticker | Company | Price | Market Cap ($M) | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | 1Y Shares % | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| [**SNDK**](https://bobmahalo.github.io/Single-Stock-Scan/SNDK.html) | Sandisk Corp | `$83.77` | $11,919.58M | `$34.68` | `$54.07` | `$92.34` | **145.68%** | `-2.91%` | `7/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **FLUX** | Flux Power Holdings, Inc. | `$0.18` | $3.88M | `$-0.36` | `$-0.17` | `$-0.05` | **128.10%** | `2.92%` | `3/9` | `2_HIGH_FCF_TURNAROUND` |
| **LIVE** | LIVE VENTURES Inc | `$5.38` | $16.45M | `$-19.90` | `$-39.03` | `$7.22` | **103.16%** | `-0.48%` | `NR/9` | `2_HIGH_FCF_TURNAROUND` |
| **MKTW** | MARKETWISE, INC. | `$17.56` | $51.54M | `$7.34` | `$-124.76` | `$-23.43` | **101.10%** | `12.97%` | `3/9` | `2_HIGH_FCF_TURNAROUND` |
| [**DLTH**](https://bobmahalo.github.io/Single-Stock-Scan/DLTH.html) | DULUTH HOLDINGS INC. | `$2.56` | $90.54M | `$-1.72` | `$-1.15` | `$4.83` | **70.55%** | `2.46%` | `7/9` | `2_HIGH_FCF_TURNAROUND` |
| **EBS** | Emergent BioSolutions Inc. | `$5.39` | $277.13M | `$-6.57` | `$-2.41` | `$1.18` | **67.98%** | `-2.10%` | `7/9` | `2_HIGH_FCF_TURNAROUND` |
| [**CRMD**](https://bobmahalo.github.io/Single-Stock-Scan/CRMD.html) | CorMedix Inc. | `$5.78` | $459.33M | `$4.42` | `$0.59` | `$1.05` | **67.02%** | `0.95%` | `6/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND · 4_CLUSTER_INSIDER_BUY` |
| **PLTK** | Playtika Holding Corp. | `$1.90` | $727.08M | `$-5.03` | `$-7.61` | `$-6.27` | **66.20%** | `1.76%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| [**CRWS**](https://bobmahalo.github.io/Single-Stock-Scan/CRWS.html) | CROWN CRAFTS INC | `$2.32` | $25.22M | `$-1.25` | `$2.00` | `$3.26` | **55.63%** | `1.58%` | `NR/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **ZEO** | Zeo Energy Corp. | `$0.24` | $1.33M | `$0.41` | `$1.65` | `$-0.98` | **52.13%** | `NR` | `4/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND · 4_CLUSTER_INSIDER_BUY` |
| **IMMR** | IMMERSION CORP | `$8.79` | $292.92M | `$3.11` | `$6.97` | `$7.25` | **48.65%** | `0.67%` | `5/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **KODK** | EASTMAN KODAK CO | `$10.40` | $1,014.00M | `$2.02` | `$-0.18` | `$6.41` | **45.86%** | `14.48%` | `6/9` | `2_HIGH_FCF_TURNAROUND` |
| [**DXC**](https://bobmahalo.github.io/Single-Stock-Scan/DXC.html) | DXC Technology Co | `$14.58` | $2,266.76M | `$-13.47` | `$-25.16` | `$16.27` | **45.44%** | `-10.72%` | `6/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **COLL** | COLLEGIUM PHARMACEUTICAL, IN | `$25.97` | $807.03M | `$-5.16` | `$-38.22` | `$-33.21` | **41.67%** | `-1.69%` | `5/9` | `2_HIGH_FCF_TURNAROUND` |
| **SENEA** | Seneca Foods Corp | `$35.77` | $244.56M | `$-4.54` | `$46.62` | `$117.32` | **37.27%** | `-1.61%` | `NR/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **LCUT** | LIFETIME BRANDS, INC | `$6.06` | $139.29M | `$-8.33` | `$-1.23` | `$3.49` | **36.42%** | `1.45%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| [**UFI**](https://bobmahalo.github.io/Single-Stock-Scan/UFI.html) | UNIFI INC | `$5.22` | $97.03M | `$-3.81` | `$3.31` | `NR` | **36.03%** | `1.24%` | `6/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **IMXI** | International Money Express, | `$4.55` | $137.50M | `$0.63` | `$0.45` | `$3.18` | **34.67%** | `1.69%` | `NR/9` | `2_HIGH_FCF_TURNAROUND` |
| **DK** | Delek US Holdings, Inc. | `$57.96` | $3,513.20M | `$-34.91` | `$-54.27` | `NR` | **34.20%** | `0.94%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| **DSP** | Viant Technology Inc. | `$9.28` | $196.95M | `$7.64` | `$7.99` | `$3.88` | **34.15%** | `10.66%` | `7/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **PBF** | PBF Energy Inc. | `$65.07` | $7,987.76M | `$-1.12` | `$-8.95` | `$64.81` | **32.86%** | `4.07%` | `3/9` | `2_HIGH_FCF_TURNAROUND` |
| **TBLA** | Taboola.com Ltd. | `$1.91` | $545.88M | `$-0.09` | `$-0.34` | `$1.31` | **32.04%** | `-6.50%` | `5/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| [**M**](https://bobmahalo.github.io/Single-Stock-Scan/M.html) | Macy's, Inc. | `$17.14` | $4,441.72M | `$-16.73` | `$-16.93` | `$13.76` | **31.70%** | `-2.53%` | `7/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **GDRX** | GoodRx Holdings, Inc. | `$2.03` | $710.62M | `$-0.46` | `$-0.10` | `$0.75` | **30.72%** | `0.65%` | `6/9` | `2_HIGH_FCF_TURNAROUND` |
| **PARR** | PAR PACIFIC HOLDINGS, INC. | `$66.81` | $3,345.64M | `$-2.51` | `$5.56` | `$43.80` | **30.69%** | `-0.43%` | `6/9` | `2_HIGH_FCF_TURNAROUND` |
| **MSGM** | Motorsport Games Inc. | `$3.21` | $17.22M | `$0.70` | `$0.47` | `$0.34` | **30.52%** | `-1.67%` | `5/9` | `2_HIGH_FCF_TURNAROUND` |
| **JVA** | COFFEE HOLDING CO INC | `$4.64` | $26.49M | `$-0.21` | `$4.29` | `$5.43` | **30.12%** | `0.00%` | `2/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **HBB** | Hamilton Beach Brands Holdin | `$26.61` | $358.06M | `$2.04` | `$10.43` | `$15.88` | **29.94%** | `-0.38%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| [**NRDS**](https://bobmahalo.github.io/Single-Stock-Scan/NRDS.html) | NERDWALLET, INC. | `$7.77` | $502.72M | `$1.03` | `$2.01` | `$3.11` | **29.04%** | `-15.86%` | `8/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **VSNT** | Versant Media Group, Inc. | `$41.28` | $5,718.85M | `$-13.53` | `$-14.55` | `$-0.65` | **28.68%** | `-3.91%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| **PMTS** | CPI Card Group Inc. | `$24.76` | $288.02M | `$-21.98` | `$-17.96` | `$-6.75` | **28.24%** | `2.15%` | `4/9` | `2_HIGH_FCF_TURNAROUND · 4_CLUSTER_INSIDER_BUY` |
| **MYPS** | PLAYSTUDIOS, Inc. | `$5.99` | $72.14M | `$7.59` | `$6.29` | `$8.07` | **28.10%** | `-4.18%` | `5/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **AMN** | AMN HEALTHCARE SERVICES INC | `$30.54` | $1,177.71M | `$-13.46` | `$-18.52` | `$-5.65` | **27.77%** | `0.39%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |
| **YELP** | YELP INC | `$17.57` | $957.44M | `$0.43` | `$-0.31` | `$4.26` | **27.47%** | `-11.38%` | `7/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **MBLY** | Mobileye Global Inc. | `$4.58` | $1,157.27M | `$5.09` | `$5.76` | `$9.19` | **27.39%** | `16.85%` | `5/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **ANDG** | Andersen Group Inc. | `$47.18` | $765.06M | `$-13.11` | `$-7.40` | `$-47.25` | **26.94%** | `NR` | `NR/9` | `2_HIGH_FCF_TURNAROUND` |
| **ADT** | ADT Inc. | `$9.98` | $7,290.70M | `$-10.47` | `$-15.53` | `$-8.38` | **26.44%** | `NR` | `7/9` | `2_HIGH_FCF_TURNAROUND` |
| **HCAT** | Health Catalyst, Inc. | `$1.29` | $98.24M | `$0.83` | `$0.54` | `$1.11` | **26.17%** | `7.67%` | `4/9` | `1_NET_CASH_FLOOR · 2_HIGH_FCF_TURNAROUND` |
| **SKYW** | SKYWEST INC | `$77.49` | $2,947.27M | `$-62.50` | `$-96.97` | `$73.88` | **25.90%** | `-5.16%` | `NR/9` | `2_HIGH_FCF_TURNAROUND` |
| **CRI** | CARTERS INC | `$33.88` | $1,243.14M | `$-19.84` | `$-5.42` | `$15.76` | **25.72%** | `0.67%` | `4/9` | `2_HIGH_FCF_TURNAROUND` |

## Bucket 3: Cannibal Buybacks (`Bucket_3_Cannibal_Buybacks`)

| Ticker | Company | Price | Market Cap ($M) | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | 1Y Shares % | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **AMCX** | AMC Global Media Inc. | `$9.37` | $392.11M | `$-31.01` | `$-35.26` | `$12.86` | **24.51%** | `-25.64%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **BTMD** | biote Corp. | `$0.71` | $19.34M | `$-4.34` | `$-4.29` | `$-2.72` | **38.31%** | `-25.32%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **IBTA** | Ibotta, Inc. | `$54.56` | $1,273.92M | `$5.34` | `$5.21` | `$10.21` | **6.39%** | `-20.52%` | `4/9` | `3_CANNIBAL_BUYBACKS` |
| **FOUR** | Shift4 Payments, Inc. | `$40.73` | $3,052.47M | `$-57.35` | `$-67.53` | `$-17.16` | **20.44%** | `-20.08%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **PAYC** | Paycom Software, Inc. | `$253.87` | $11,432.98M | `$-13.98` | `$-21.99` | `$13.95` | **5.76%** | `-19.97%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **YEXT** | Yext, Inc. | `$7.07` | $699.78M | `$-1.36` | `$-2.52` | `$-0.76` | **7.57%** | `-19.68%` | `7/9` | `3_CANNIBAL_BUYBACKS` |
| **PRKS** | United Parks & Resorts Inc. | `$30.74` | $1,396.74M | `$-52.10` | `$-64.88` | `$-13.19` | **10.76%** | `-16.71%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **ZD** | ZIFF DAVIS, INC. | `$47.71` | $1,579.31M | `$15.54` | `$8.40` | `$18.25` | **6.87%** | `-16.21%` | `7/9` | `3_CANNIBAL_BUYBACKS` |
| **PINS** | PINTEREST, INC. | `$19.58` | $11,408.33M | `$-2.69` | `$1.18` | `$4.37` | **11.06%** | `-16.11%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| [**NRDS**](https://bobmahalo.github.io/Single-Stock-Scan/NRDS.html) | NERDWALLET, INC. | `$7.77` | $502.72M | `$1.03` | `$2.01` | `$3.11` | **29.04%** | `-15.86%` | `8/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **BFAM** | BRIGHT HORIZONS FAMILY SOLUT | `$46.19` | $2,213.93M | `$-41.52` | `$-50.00` | `$-22.54` | **11.44%** | `-15.25%` | `8/9` | `3_CANNIBAL_BUYBACKS` |
| **DBX** | DROPBOX, INC. | `$35.57` | $8,006.81M | `$-14.49` | `$-16.59` | `$-11.89` | **11.43%** | `-15.09%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **CRM** | Salesforce, Inc. | `$152.53` | $121,413.88M | `$-44.07` | `$-64.87` | `$-36.35` | **11.90%** | `-15.05%` | `7/9` | `3_CANNIBAL_BUYBACKS` |
| **PD** | PagerDuty, Inc. | `$17.10` | $1,334.73M | `$-2.26` | `$-1.33` | `$1.13` | **8.81%** | `-14.95%` | `7/9` | `3_CANNIBAL_BUYBACKS` |
| **DIN** | Dine Brands Global, Inc. | `$36.79` | $452.33M | `$-126.31` | `$-143.12` | `$-86.47` | **11.81%** | `-14.76%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **PGNY** | Progyny, Inc. | `$38.43` | $2,830.27M | `$1.24` | `$2.75` | `$5.35` | **6.35%** | `-14.57%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| [**HOG**](https://bobmahalo.github.io/Single-Stock-Scan/HOG.html) | HARLEY-DAVIDSON, INC. | `$29.14` | $2,942.92M | `$-3.41` | `$2.82` | `$29.39` | **10.60%** | `-14.52%` | `8/9` | `3_CANNIBAL_BUYBACKS · 4_CLUSTER_INSIDER_BUY` |
| **CHTR** | CHARTER COMMUNICATIONS, INC. | `$177.66` | $20,776.35M | `$-922.84` | `$-1,217.90` | `$-160.46` | **18.91%** | `-14.26%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **BILL** | BILL Holdings, Inc. | `$61.70` | $5,298.98M | `$-27.54` | `$6.49` | `$8.80` | **7.81%** | `-14.25%` | `4/9` | `3_CANNIBAL_BUYBACKS` |
| **MIDD** | MIDDLEBY Corp | `$127.24` | $5,542.00M | `$-40.28` | `$-33.88` | `$-18.52` | **6.72%** | `-13.53%` | `4/9` | `3_CANNIBAL_BUYBACKS` |
| **CPRI** | Capri Holdings Ltd | `$13.18` | $1,362.15M | `$-13.35` | `$-19.09` | `$-6.61` | **13.51%** | `-13.26%` | `8/9` | `3_CANNIBAL_BUYBACKS` |
| **IIIV** | i3 Verticals, Inc. | `$20.12` | $597.83M | `$-4.04` | `$-6.13` | `$-5.60` | **8.91%** | `-13.10%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **SMPL** | Simply Good Foods Co | `$13.00` | $1,129.21M | `$-2.50` | `$-1.74` | `$-0.61` | **13.90%** | `-13.01%` | `5/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **CARS** | Cars.com Inc. | `$16.98` | $884.25M | `$-7.58` | `$-6.77` | `$-4.06` | **17.03%** | `-12.94%` | `6/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **ETSY** | ETSY INC | `$70.49` | $6,076.65M | `$-11.15` | `$-14.41` | `$-8.30` | **9.75%** | `-12.66%` | `4/9` | `3_CANNIBAL_BUYBACKS` |
| **TENB** | Tenable Holdings, Inc. | `$61.83` | $6,461.71M | `$-10.76` | `$-9.45` | `$-7.84` | **4.34%** | `-12.43%` | `7/9` | `3_CANNIBAL_BUYBACKS` |
| **AN** | AUTONATION, INC. | `$175.52` | $5,613.75M | `$-30.15` | `$-268.86` | `$-12.65` | **0.41%** | `-12.31%` | `5/9` | `3_CANNIBAL_BUYBACKS · 4_CLUSTER_INSIDER_BUY` |
| **ZG** | ZILLOW GROUP, INC. | `$26.49` | $5,968.33M | `$0.54` | `$3.01` | `$5.11` | **5.24%** | `-12.07%` | `7/9` | `3_CANNIBAL_BUYBACKS` |
| **CROX** | Crocs, Inc. | `$136.16` | $6,226.15M | `$-32.80` | `$-41.73` | `$-8.13` | **12.11%** | `-11.92%` | `5/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **FCN** | FTI CONSULTING, INC | `$203.92` | $5,557.67M | `$-36.68` | `$-21.74` | `$2.62` | **6.36%** | `-11.73%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **YELP** | YELP INC | `$17.57` | $957.44M | `$0.43` | `$-0.31` | `$4.26` | **27.47%** | `-11.38%` | `7/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **HGV** | Hilton Grand Vacations Inc. | `$37.82` | $2,867.62M | `NR` | `NR` | `$-8.97` | **16.49%** | `-11.36%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| [**PYPL**](https://bobmahalo.github.io/Single-Stock-Scan/PYPL.html) | PayPal Holdings, Inc. | `$54.48` | $45,254.26M | `$-4.77` | `$-1.91` | `$10.25` | **13.92%** | `-11.22%` | `8/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **UTMD** | UTAH MEDICAL PRODUCTS INC | `$69.54` | $198.16M | `$29.74` | `$33.48` | `$37.00` | **5.48%** | `-11.05%` | `NR/9` | `3_CANNIBAL_BUYBACKS` |
| **DVA** | DAVITA INC. | `$161.34` | $10,148.29M | `$-205.04` | `$-200.57` | `$-132.91` | **12.75%** | `-10.91%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| [**DXC**](https://bobmahalo.github.io/Single-Stock-Scan/DXC.html) | DXC Technology Co | `$14.58` | $2,266.76M | `$-13.47` | `$-25.16` | `$16.27` | **45.44%** | `-10.72%` | `6/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| **GDDY** | GoDaddy Inc. | `$106.46` | $12,910.90M | `NR` | `NR` | `$-38.78` | **13.51%** | `-10.26%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| **CVEO** | Civeo Corp | `$33.15` | $342.67M | `$-19.77` | `$-16.46` | `$6.95` | **8.62%** | `-10.23%` | `6/9` | `3_CANNIBAL_BUYBACKS` |
| **DHX** | DHI GROUP, INC. | `$3.76` | $159.71M | `$-0.83` | `$-1.66` | `$-1.08` | **13.93%** | `-9.93%` | `4/9` | `2_HIGH_FCF_TURNAROUND · 3_CANNIBAL_BUYBACKS` |
| [**ZUMZ**](https://bobmahalo.github.io/Single-Stock-Scan/ZUMZ.html) | Zumiez Inc | `$10.73` | $163.81M | `$-11.38` | `$-3.01` | `$15.87` | **12.95%** | `-9.93%` | `8/9` | `3_CANNIBAL_BUYBACKS` |

## Bucket 4: Cluster & C-Suite Insider Buying (`Bucket_4_Cluster_Insider_Buy`)

| Ticker | Company | Price | Market Cap ($M) | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | 1Y Shares % | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **BRVE** | Braveheart Bio, Inc. | `$29.84` | $2,681.73M | `$1.34` | `$3.81` | `$5.54` | **NR** | `1,765.60%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| [**GME**](https://bobmahalo.github.io/Single-Stock-Scan/GME.html) | GameStop Corp. | `$20.88` | $10,542.00M | `$4.34` | `$4.13` | `$15.14` | **7.03%** | `12.70%` | `6/9` | `4_CLUSTER_INSIDER_BUY` |
| **DPC** | DPC Holdings PLC | `$34.27` | $5,119.70M | `$1.17` | `$1.93` | `$4.42` | **NR** | `32.56%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **SCTX** | Scribe Therapeutics, Inc. | `$11.23` | $212.67M | `$8.81` | `$6.13` | `$6.61` | **NR** | `496.86%` | `NR/9` | `1_NET_CASH_FLOOR · 4_CLUSTER_INSIDER_BUY` |
| **LILA** | Liberty Latin America Ltd. | `$10.14` | $1,974.26M | `$-43.57` | `$-46.82` | `$-13.43` | **NR** | `-6.26%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **COHR** | COHERENT CORP. | `$239.46` | $47,163.72M | `$-13.17` | `$-3.36` | `$34.94` | **-3.89%** | `25.33%` | `6/9` | `4_CLUSTER_INSIDER_BUY` |
| **SMMT** | Summit Therapeutics Inc. | `$21.43` | $17,138.94M | `$0.76` | `$0.67` | `$0.70` | **-3.07%** | `7.43%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **FUN** | Six Flags Entertainment Corp | `$8.80` | $900.33M | `$-47.73` | `$-60.39` | `$-22.78` | **NR** | `0.82%` | `4/9` | `4_CLUSTER_INSIDER_BUY` |
| **CGON** | CG Oncology, Inc. | `$72.58` | $6,482.77M | `$0.21` | `$10.66` | `$10.98` | **-2.92%** | `10.73%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **QNT** | Quantinuum Inc. | `$57.79` | $2,127.07M | `$51.73` | `$49.68` | `$-8.62` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR · 4_CLUSTER_INSIDER_BUY` |
| **RAPP** | Rapport Therapeutics, Inc. | `$21.31` | $1,263.25M | `$6.51` | `$6.41` | `$6.60` | **-9.59%** | `24.38%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **DOLE** | Dole plc | `$14.17` | $1,327.68M | `$-9.93` | `$-12.49` | `$6.70` | **NR** | `-1.10%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **UBER** | Uber Technologies, Inc | `$58.37` | $119,185.59M | `$-4.01` | `$-11.87` | `$7.69` | **8.74%** | `-1.73%` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| **BLSM** | BlossomHill Therapeutics, In | `$12.65` | $402.08M | `$7.08` | `NR` | `$6.64` | **NR** | `NR` | `NR/9` | `1_NET_CASH_FLOOR · 4_CLUSTER_INSIDER_BUY` |
| **FBIN** | Fortune Brands Innovations,  | `$43.61` | $5,166.72M | `$-19.94` | `$-15.91` | `NR` | **10.73%** | `-1.38%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **AMR** | Alpha Metallurgical Resource | `$146.89` | $1,859.93M | `$25.13` | `$7.16` | `$114.49` | **NR** | `-1.52%` | `4/9` | `4_CLUSTER_INSIDER_BUY` |
| **ANGX** | Angel Studios, Inc. | `$5.06` | $958.09M | `$-0.18` | `$-0.90` | `NR` | **NR** | `20.76%` | `4/9` | `4_CLUSTER_INSIDER_BUY` |
| **PMTS** | CPI Card Group Inc. | `$24.76` | $288.02M | `$-21.98` | `$-17.96` | `$-6.75` | **28.24%** | `2.15%` | `4/9` | `2_HIGH_FCF_TURNAROUND · 4_CLUSTER_INSIDER_BUY` |
| **JUSH** | Jushi Holdings Inc. | `NR` | NR | `$-1.11` | `$-2.53` | `$-1.37` | **NR** | `1.53%` | `3/9` | `4_CLUSTER_INSIDER_BUY` |
| **DMRA** | Damora Therapeutics, Inc. | `$32.54` | $2,014.38M | `$5.63` | `$7.99` | `$8.01` | **NR** | `4,564.27%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **CTEV** | Claritev Corp | `$20.53` | $350.55M | `$-276.41` | `$-280.77` | `$-256.48` | **-7.93%** | `3.32%` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| **CDNL** | Cardinal Infrastructure Grou | `$5.70` | $117.40M | `NR` | `NR` | `$1.53` | **-10.03%** | `NR` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **BSX** | BOSTON SCIENTIFIC CORP | `$45.90` | $66,530.82M | `$-8.20` | `$-7.88` | `$0.02` | **5.01%** | `-2.22%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **GLOO** | Gloo Holdings, Inc. | `$1.73` | $157.52M | `$-0.25` | `$-0.46` | `$-0.14` | **-40.74%** | `1,002.53%` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| **LWAY** | Lifeway Foods, Inc. | `$20.23` | $305.64M | `$-0.38` | `$-0.08` | `$4.52` | **-11.53%** | `-0.79%` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| **APLD** | Applied Digital Corp. | `$10.71` | $3,238.57M | `$-11.53` | `$-12.65` | `$5.12` | **NR** | `8.12%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| [**APTV**](https://bobmahalo.github.io/Single-Stock-Scan/APTV.html) | Aptiv PLC | `$36.54` | $7,396.79M | `$-24.82` | `$-15.92` | `$15.01` | **5.31%** | `-6.32%` | `8/9` | `3_CANNIBAL_BUYBACKS · 4_CLUSTER_INSIDER_BUY` |
| **ACDC** | ProFrac Holding Corp. | `$3.79` | $690.25M | `$-5.48` | `$-6.42` | `$0.71` | **-2.30%** | `0.69%` | `3/9` | `4_CLUSTER_INSIDER_BUY` |
| **TENX** | TENAX THERAPEUTICS, INC. | `$1.03` | $47.13M | `NR` | `$2.39` | `$2.39` | **NR** | `34.50%` | `NR/9` | `1_NET_CASH_FLOOR · 4_CLUSTER_INSIDER_BUY` |
| **INBX** | Inhibrx Biosciences, Inc. | `$71.56` | $1,056.88M | `$-5.55` | `$-6.72` | `$-5.81` | **-12.56%** | `1.55%` | `2/9` | `4_CLUSTER_INSIDER_BUY` |
| **GPUS** | Hyperscale Data, Inc. | `$0.12` | $18.73M | `$-0.04` | `$-1.04` | `$0.60` | **-673.09%** | `1,865.90%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **USAR** | USA Rare Earth, Inc. | `$6.45` | $1,846.91M | `$2.73` | `$-3.17` | `NR` | **NR** | `179.12%` | `3/9` | `4_CLUSTER_INSIDER_BUY` |
| **LOGC** | ContextLogic Holdings Inc. | `NR` | NR | `$-4.42` | `$-4.36` | `$-5.26` | **NR** | `23,867.00%` | `2/9` | `4_CLUSTER_INSIDER_BUY` |
| **DKS** | DICK'S SPORTING GOODS, INC. | `$121.95` | $10,509.16M | `$-65.10` | `$27.27` | `$38.06` | **3.54%** | `-1.08%` | `3/9` | `4_CLUSTER_INSIDER_BUY` |
| **HUBS** | HUBSPOT INC | `$159.32` | $7,780.62M | `$18.37` | `$4.63` | `$26.61` | **10.83%** | `-6.77%` | `6/9` | `3_CANNIBAL_BUYBACKS · 4_CLUSTER_INSIDER_BUY` |
| **XBP** | XBP Global Holdings, Inc. | `$2.08` | $29.64M | `$-24.55` | `$-41.39` | `$-33.50` | **-132.63%** | `-60.42%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **EQPT** | EquipmentShare.com Inc | `$17.16` | $3,878.16M | `$-20.63` | `$-17.15` | `$5.53` | **NR** | `193.51%` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| **CSQR** | Csquare, Inc. | `$16.39` | $2,731.13M | `$-24.84` | `$-28.83` | `$-1.18` | **NR** | `NR` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **MTDR** | Matador Resources Co | `$46.25` | $5,723.33M | `$-13.99` | `$-56.76` | `$46.32` | **NR** | `-0.42%` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| **TTMI** | TTM TECHNOLOGIES INC | `$66.14` | $6,969.54M | `$-8.35` | `$-5.30` | `$11.10` | **0.21%** | `1.98%` | `7/9` | `4_CLUSTER_INSIDER_BUY` |

## Deep Tangible Book Discount (`TBV >= 80%` of Price — `181` Non-Cash-Floor Qualifiers)

| Ticker | Company | Price | Market Cap ($M) | TBV/Price % | Net Cash (Ex-Debt)/Sh | Graham NCAV/Sh | TBV/Sh | FCF Yield | Piotroski | Buckets |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **PSEC** | PROSPECT CAPITAL CORP | `$1.17` | $651.68M | **441.18%** | `NR` | `NR` | `$5.16` | `NR` | `NR/9` | `—` |
| **TTGT** | TechTarget, Inc. | `$1.57` | $114.28M | **429.18%** | `$0.34` | `$-2.70` | `$6.74` | `6.70%` | `5/9` | `—` |
| **BATL** | BATTALION OIL CORP | `$0.69` | $41.35M | **408.89%** | `$-1.24` | `$-1.96` | `$2.84` | `NR` | `6/9` | `—` |
| **SGA** | SAGA COMMUNICATIONS INC | `$5.88` | $37.36M | **374.80%** | `$2.89` | `$-0.17` | `$22.04` | `-12.92%` | `NR/9` | `—` |
| **AWX** | AVALON HOLDINGS CORP | `$2.87` | $11.17M | **364.21%** | `$-5.89` | `$-7.57` | `$10.43` | `17.08%` | `5/9` | `—` |
| **TLRY** | Tilray Brands, Inc. | `$1.67` | $246.81M | **335.71%** | `$0.34` | `$0.58` | `$5.61` | `NR` | `3/9` | `4_CLUSTER_INSIDER_BUY` |
| **ICMB** | Investcorp Credit Management | `$0.90` | $13.00M | **335.66%** | `NR` | `NR` | `$3.02` | `NR` | `NR/9` | `—` |
| **GWAV** | Greenwave Technology Solutio | `$1.68` | $5.01M | **317.88%** | `NR` | `NR` | `$5.34` | `NR` | `3/9` | `—` |
| **AMS** | AMERICAN SHARED HOSPITAL SER | `$1.03` | $6.88M | **309.30%** | `$0.44` | `$-1.32` | `$3.19` | `NR` | `5/9` | `4_CLUSTER_INSIDER_BUY` |
| **REI** | RING ENERGY, INC. | `$0.94` | $243.60M | **303.49%** | `$-0.00` | `$-1.96` | `$2.84` | `NR` | `4/9` | `4_CLUSTER_INSIDER_BUY` |
| **AMPY** | Amplify Energy Corp. | `$3.50` | $140.01M | **298.72%** | `$0.11` | `$-2.63` | `$10.46` | `NR` | `7/9` | `—` |
| **CLW** | Clearwater Paper Corp | `$17.16` | $276.99M | **285.97%** | `$-35.73` | `$-14.60` | `$49.07` | `20.51%` | `6/9` | `4_CLUSTER_INSIDER_BUY` |
| **DJT** | Trump Media & Technology Gro | `$1.72` | $478.90M | **272.62%** | `$1.74` | `$-0.96` | `$4.69` | `-3.41%` | `NR/9` | `—` |
| **BCIC** | BCP Investment Corp | `$4.93` | $61.08M | **266.32%** | `NR` | `NR` | `$13.13` | `NR` | `NR/9` | `—` |
| **TPVG** | TriplePoint Venture Growth B | `$3.26` | $133.15M | **255.30%** | `NR` | `NR` | `$8.32` | `NR` | `NR/9` | `—` |
| **GTIM** | Good Times Restaurants Inc. | `$1.08` | $11.41M | **255.26%** | `NR` | `NR` | `$2.76` | `19.27%` | `NR/9` | `—` |
| **HFFG** | HF Foods Group Inc. | `$1.35` | $75.06M | **251.53%** | `NR` | `NR` | `$3.40` | `18.50%` | `4/9` | `—` |
| **AFCG** | Advanced Flower Capital Inc. | `$3.43` | $76.84M | **249.28%** | `NR` | `NR` | `$8.55` | `NR` | `NR/9` | `—` |
| **CION** | CION Investment Corp | `$5.36` | $263.73M | **246.26%** | `NR` | `NR` | `$13.20` | `NR` | `NR/9` | `—` |
| **HOV** | HOVNANIAN ENTERPRISES INC | `$47.68` | $325.37M | **245.43%** | `NR` | `NR` | `$117.02` | `18.95%` | `NR/9` | `—` |
| **OFS** | OFS Capital Corp | `$3.26` | $43.68M | **226.27%** | `NR` | `NR` | `$7.38` | `NR` | `NR/9` | `—` |
| **BSEM** | BioStem Technologies, Inc. | `$0.40` | $7.68M | **218.80%** | `$-0.01` | `$-0.48` | `$0.88` | `NR` | `NR/9` | `—` |
| [**LOVE**](https://bobmahalo.github.io/Single-Stock-Scan/LOVE.html) | Lovesac Co | `$6.20` | $88.05M | **215.32%** | `$-11.59` | `$-8.48` | `$13.35` | `19.13%` | `6/9` | `4_CLUSTER_INSIDER_BUY` |
| **SCM** | Stellus Capital Investment C | `$5.94` | $167.39M | **208.70%** | `NR` | `NR` | `$12.40` | `NR` | `NR/9` | `—` |
| **PNNT** | PENNANTPARK INVESTMENT CORP | `$3.05` | $199.15M | **208.28%** | `NR` | `NR` | `$6.35` | `NR` | `NR/9` | `—` |
| **NUS** | NU SKIN ENTERPRISES, INC. | `$5.16` | $251.18M | **201.59%** | `$-2.14` | `$-1.26` | `$10.40` | `-10.45%` | `7/9` | `—` |
| **AVXL** | ANAVEX LIFE SCIENCES CORP. | `$0.55` | $49.14M | **199.11%** | `NR` | `NR` | `$1.10` | `NR` | `NR/9` | `—` |
| **RVII** | Robinhood Ventures Fund II | `$11.77` | $106.71M | **197.20%** | `NR` | `NR` | `$23.21` | `NR` | `NR/9` | `—` |
| **NC** | NACCO INDUSTRIES INC | `$30.58` | $230.85M | **192.93%** | `$-8.81` | `$-0.50` | `$59.00` | `NR` | `5/9` | `—` |
| **CLNE** | Clean Energy Fuels Corp. | `$1.30` | $286.64M | **192.20%** | `$-0.75` | `$-0.62` | `$2.50` | `15.63%` | `4/9` | `2_HIGH_FCF_TURNAROUND · 4_CLUSTER_INSIDER_BUY` |
| **BKV** | BKV Corp | `$10.85` | $1,171.71M | **190.10%** | `$-12.84` | `$-15.87` | `$20.63` | `3.53%` | `NR/9` | `4_CLUSTER_INSIDER_BUY` |
| **SHOE** | SHOE STATION GROUP INC | `$12.15` | $321.28M | **190.10%** | `$-9.38` | `$3.79` | `$23.10` | `14.27%` | `5/9` | `3_CANNIBAL_BUYBACKS` |
| [**DLTH**](https://bobmahalo.github.io/Single-Stock-Scan/DLTH.html) | DULUTH HOLDINGS INC. | `$2.56` | $90.54M | **188.56%** | `$-1.72` | `$-1.15` | `$4.83` | `70.55%` | `7/9` | `2_HIGH_FCF_TURNAROUND` |
| **ASIX** | AdvanSix Inc. | `$13.58` | $366.78M | **188.51%** | `$-14.37` | `$-16.92` | `$25.60` | `1.05%` | `NR/9` | `—` |
| **CCAP** | Crescent Capital BDC, Inc. | `$9.57` | $352.62M | **185.17%** | `NR` | `NR` | `$17.72` | `NR` | `NR/9` | `—` |
| **INR** | INFINITY NATURAL RESOURCES,  | `$11.08` | $215.34M | **180.25%** | `$-26.49` | `$-33.27` | `$19.97` | `NR` | `7/9` | `4_CLUSTER_INSIDER_BUY` |
| **PFX** | PhenixFIN Corp | `$48.00` | $92.17M | **179.53%** | `NR` | `NR` | `$86.17` | `NR` | `NR/9` | `—` |
| **KSS** | KOHLS Corp | `$22.16` | $2,458.99M | **177.96%** | `$-29.50` | `$3.47` | `$39.44` | `NR` | `6/9` | `—` |
| **HRZN** | Horizon Technology Finance C | `$3.15` | $205.17M | **176.51%** | `NR` | `NR` | `$5.56` | `NR` | `NR/9` | `—` |
| **NMFC** | New Mountain Finance Corp | `$6.19` | $584.66M | **172.42%** | `NR` | `NR` | `$10.67` | `NR` | `NR/9` | `—` |

---

<details markdown="1">
<summary><b>📖 Open SEC Data Lake Methodology, `68`-Column Schema Dictionary & Forensic Formulas (Click to Expand)</b></summary>

### 1. Why a Normalized SEC XBRL Data Lake?
Publicly traded U.S. companies file quarterly (`10-Q`) and annual (`10-K`) financial statements with the SEC using XBRL (`us-gaap` taxonomy). Because different CPA firms use different XBRL tags for identical economic concepts, raw SEC queries frequently return blank cells (`NR`). Our ingestion layer maps ranked tag hierarchies and derived accounting identities ([`xbrl_aliases.yaml`](https://bobmahalo.github.io/morning-briefing/data/xbrl_aliases.yaml)) across **`5,312` active `10-K`/`10-Q` SEC filers** (`3,886` operating companies + `1,426` Financials/REITs), computes discrete Q4 values ($\text{FY} - \text{YTD}_3$), applies 1,000x share-unit scaling guards, and exports **`68` standardized columns**.

### 2. Schema Separation: Un-Opinionated Building Blocks vs. Strategy Buckets

| Column Group | Column Names / Examples | Intended Use Case |
| :--- | :--- | :--- |
| **Identity & Classification (`Cols 1–8`)** | `Ticker`, `CIK`, `Company_Name`, `Exchange`, `SIC_Code`, `SIC_Description`, `Is_Financial_Or_REIT`, `Latest_Period_End` | Universe filtering, sector/SIC peer benchmarking, and filing freshness checks. |
| **Market Pricing & Enterprise Scale (`Cols 9–13`)** | `Share_Price`, `Google_Sheets_Live_Price_Formula`, `Shares_Outstanding_M`, `Market_Cap_M`, `Enterprise_Value_M` | Live valuation multiples and Google Sheets integration. |
| **Per-Share Liquidation Floors & Yields (`Cols 14–24`)** | `Net_Cash_Ex_Debt_Per_Share`, `Graham_NCAV_Per_Share`, `Tangible_Book_Per_Share`, `FCF_Per_Share_TTM`, `FCF_to_Price_Yield_Pct`, `EBIT_to_EV_Yield_Pct` | Downside floor anchoring and inverted yield ranking (avoids negative-denominator P/E distortion). |
| **Raw TTM Flow & Balance Sheet Totals (`Cols 25–39`)** | `Revenue_TTM_M`, `Operating_Income_TTM_M`, `Net_Income_TTM_M`, `Operating_Cash_Flow_TTM_M`, `Free_Cash_Flow_TTM_M`, `Total_Cash_M`, `Total_Debt_M`, `Total_Liabilities_M`, `Stock_Buybacks_TTM_M`, `Stock_Issued_TTM_M`, `Dividends_Paid_TTM_M` | Raw dollar building blocks ($M) so external quants can construct any custom formula without re-parsing SEC filings. |
| **Efficiency, Growth & Share Dilution (`Cols 40–50`)** | `Gross_Margin_TTM_Pct`, `Operating_Margin_TTM_Pct`, `ROIC_TTM_Pct`, `ROIC_5Y_Median_Pct`, `Current_Ratio`, `Revenue_5Y_CAGR_Pct`, `Share_Count_1Y_Change_Pct`, `Share_Count_5Y_CAGR_Pct`, `Shareholder_Yield_Pct` | Quality compounder screening, capital allocation audits, and cannibal buyback tracking. |
| **Forensic Accounting & Insider Flow (`Cols 51–60`)** | `Piotroski_F_Score`, `Altman_Z_Score`, `Altman_Zone`, `Beneish_M_Score`, `SBC_Pct_OCF_TTM`, `Insider_Open_Market_Buys_12M`, `Insider_C_Suite_Buyers_12M`, `Insider_Net_Buy_USD_12M` | Solvency verification, earnings manipulation screening, and OpenInsider Form 4 cluster tracking. |
| **Optional Strategy Sieves (`Cols 61–68`)** | `Is_Dilution_Vampire` (`498` flagged), `Bucket_1_Net_Cash_Floor` (`156`), `Bucket_2_High_FCF_Turnaround` (`122`), `Bucket_3_Cannibal_Buybacks` (`298`), `Bucket_4_Cluster_Insider_Buy` (`288`), `Buckets_Count` | Optional deep-value hunting buckets feeding our `25`-stock Stage 1 Convergence Shortlist. |

### 3. Core Mathematical & Forensic Formulas

| Metric | Exact Mathematical Formula | Institutional Interpretation |
| :--- | :--- | :--- |
| **Net Cash (Ex-Debt) / Share** | $$\frac{\text{Cash \& ST Investments} - \text{Total Debt}}{N_{\text{diluted}}}$$ | Hard net cash cushion per share after extinguishing 100% of funded debt. |
| **Graham NCAV / Share** | $$\frac{\text{Current Assets} - \text{Total Liabilities} - \text{Preferred Stock}}{N_{\text{diluted}}}$$ | Benjamin Graham Net-Net liquidation floor (strict arbitrage requires $P \le 0.67 \times \text{NCAV}$). |
| **Tangible Book Value (TBV) / Share** | $$\frac{\text{Stockholders' Equity} - \text{Goodwill} - \text{Intangibles}}{N_{\text{diluted}}}$$ | Physical net worth per share stripping out M&A accounting goodwill. |
| **Altman Z-Score (5-Factor)** | $$Z = 1.2 X_1 + 1.4 X_2 + 3.3 X_3 + 0.6 X_4 + 0.999 X_5$$ | Solvency index across Operating Universe (`> 2.99` Safe, `1.81–2.99` Grey, `< 1.81` Distress). |
| **Period-Locked Flows & CapEx Guard** | $\text{FCF}_t = \text{OCF}_t - \text{CapEx}_t \le \text{OCF}_t$ (same column `TTM` or `FY`) | Zero stale-FY backfill onto active TTM rows; fails closed (`FCF = NR`) on missing or negative same-period CapEx. |
| **Bucket 1 vs. Deep TBV Split** | `Bucket_1`: Net Cash `>= 50%` (`NCAV > 0`) or NCAV `>= 50%`; Deep TBV (`>= 80%`) tracked separately | Keeps leveraged asset discounts out of liquid cash floors while surfacing `181` Deep TBV names separately. |
| **Step A Dilution Quarantine** | (`FCF < 0` & `1Y Shares > +15%` or `Stock_Issued >= 10% MCap` or `< 4Q` runway) or (`OCF < 0` & `Beneish M > -1.78`) | Quarantines `498` chronic equity diluters (`Is_Dilution_Vampire = True`). |

</details>
