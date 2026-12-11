# Dataverse Round 2 – Case Study Challenge: CivicLine

**CivicLine: City Service Request Analytics**  
Analysis notebook, documentation, and findings log for the Dataverse Round 2 Case Study Challenge.

---

## Challenge & Deliverable Summary
- **Platform:** CivicLine (NYC non-emergency 311 service requests across 14 city agencies).
- **Dataset Period:** Requests created **1 October 2026 – 31 October 2026** (status snapshot as of **3 December 2026**).
- **Critical Sampling Rule:** Only a **random 25% sample of NYPD requests** is included (`Sample Weight = 4` for NYPD; `1` for all other rows). All total/share volume estimates must apply `Sample Weight` and explicitly state it. Within-NYPD averages, medians, and rates are unaffected.
- **Final Deliverable (`TeamName_Dataverse_R2.pptx` / `.pdf`):**
  - Cover slide (team & member names — excluded from limit)
  - **Slide 1 — Data Understanding:** Contents, cleaning steps, and explicit assumptions
  - **Slide 2 — Key Insights:** Visualized findings + at least one independent/unique insight
  - **Slide 3 — Recommendations:** Practical actions tied to insights
  - Thank-you slide (excluded from limit)
  - *Strictly no appendix, backup, or extra slides.*

---

## Repository Files
- `civicline_analysis.ipynb` — Main Jupyter notebook organized section-by-section.
- `Dataverse Round 2 - Case Study Challenge CivicLine.pdf` — Case brief and evaluation criteria.
- `Dataverse Round 2 - Data Dictionary.pdf` — Schema, agency definitions, preparation notes, and data quirks.
- `dataverse_r2_oct2026.csv` — Provided dataset (58.6 MB; kept local / untracked in git to avoid repository bloat).

---

## Analysis Log

### Section 1 – Dataset Understanding
Executed in `civicline_analysis.ipynb` (`pandas 3.0.2`, Python `3.11.9`).

#### 1.1 Dataset Shape
- **229,172 rows × 17 columns** (`(229172, 17)`)

#### 1.2 Column Schema, Data Types & Missing Values
| Column Name | Inferred Dtype | Non-Null Count | Null Count | Notes |
| :--- | :--- | ---: | ---: | :--- |
| `Unique Key` | `int64` | 229,172 | 0 | Primary request ID |
| `Created Date` | `str` | 229,172 | 0 | Needs datetime parsing |
| `Closed Date` | `str` | 200,309 | 28,863 | Blank unless `Status = Closed` |
| `Resolution Hours` | `float64` | 200,309 | 28,863 | Blank unless `Status = Closed` |
| `Agency` | `str` | 229,172 | 0 | 14 city agencies |
| `Complaint Type` | `str` | 229,172 | 0 | 170 labels (near-duplicates expected) |
| `Descriptor` | `str` | 224,645 | 4,527 | Sub-category detail |
| `Location Type` | `str` | 203,242 | 25,930 | Place type |
| `Borough` | `str` | 229,172 | 0 | 5 boroughs + `Unspecified` |
| `Zip Code` | `float64` | 226,465 | 2,707 | Loaded as `float64` due to NaNs |
| `Community Board` | `str` | 229,172 | 0 | 59 boards + special-area codes |
| `Latitude` | `float64` | 224,437 | 4,735 | Rounded (~11 m) |
| `Longitude` | `float64` | 224,437 | 4,735 | Rounded (~11 m) |
| `Channel` | `str` | 229,172 | 0 | Reporting channel |
| `Status` | `str` | 229,172 | 0 | Request status |
| `Resolution Summary` | `str` | 219,493 | 9,679 | First sentence of agency note |
| `Sample Weight` | `int64` | 229,172 | 0 | `4` for NYPD, `1` for all others |

#### 1.3 Sample Records Observations
- First 10 rows (`2026-10-01 00:01:49` to `00:04:12`) already exhibit real-world quirks: a `0.00`-hour closed `DOB` record (`Unique Key` `70612928`), `Unknown` channel, and missing `Location Type` / `Resolution Summary`.
- Last 10 rows (`2026-10-31 23:43:18` to `23:44:52`) show late-October requests closing in November 2026 (`Closed Date` up to `2026-11-23`).

#### 1.4 Unique Category Counts (excluding NaN)
- **Key dimensions:**
  - `Agency`: **14** (0 missing)
  - `Complaint Type`: **170** (0 missing)
  - `Borough`: **6** (0 missing — includes `Unspecified`)
  - `Community Board`: **77** (0 missing)
  - `Channel`: **5** (0 missing)
- **Additional categorical/text fields:**
  - `Descriptor`: **762** (4,527 missing)
  - `Resolution Summary`: **453** (9,679 missing)
  - `Zip Code`: **245** (2,707 missing)
  - `Location Type`: **132** (25,930 missing)
  - `Status`: **6** (0 missing)

#### 1.5 Date Range & Scope Verification
- `Created Date`: **`2026-10-01 00:01:49`** to **`2026-10-31 23:44:52`** (0 invalid/missing).
- **Records with `Created Date` outside October 2026:** **0**.
- `Closed Date`: **`2026-10-01 00:03:50`** to **`2026-12-02 02:22:23`**.

#### 1.6 Primary Key Uniqueness
- **Total rows:** `229,172`
- **Distinct `Unique Key` values:** `229,172`
- **Duplicate `Unique Key` count:** **0** (`Unique Key` is strictly unique).

---

### Section 2 – Data Quality Assessment
Executed in `civicline_analysis.ipynb` (identifying and quantifying quirks without deleting records).

#### 2.1 Overall Reliability Verdict
The dataset is **structurally reliable and internally consistent** for analysis:
- **0** duplicate `Unique Key`s or exact full-row duplicates.
- **0** unparseable dates, negative durations, `Closed Date < Created Date`, or snapshot-date violations.
- **0** mismatches between `Status == 'Closed'` and presence of `Closed Date` / `Resolution Hours` (and `0` non-closed rows with resolution fields).
- **0** invalid/out-of-NYC coordinates (when present) and **0** `Sample Weight` inconsistencies (`NYPD = 4` for all 39,328 rows; `1` for all 189,844 non-NYPD rows).
- **0** whitespace or capitalization collisions in category strings.

#### 2.2 Missing Values (Count & %)
| Column | Missing Count | Missing (%) |
| :--- | ---: | ---: |
| `Closed Date` | 28,863 | 12.59% |
| `Resolution Hours` | 28,863 | 12.59% |
| `Location Type` | 25,930 | 11.31% |
| `Resolution Summary` | 9,679 | 4.22% |
| `Latitude` | 4,735 | 2.07% |
| `Longitude` | 4,735 | 2.07% |
| `Descriptor` | 4,527 | 1.98% |
| `Zip Code` | 2,707 | 1.18% |
| All other 9 columns | 0 | 0.00% |

#### 2.3 Suspicious & Notable Records
- **Near-exact duplicates (identical except `Unique Key`):** **3,093 rows (1.35%)**
- **Zero `Resolution Hours` (`== 0.00`):** **1,707 rows (0.74%)** — concentrated in `DOB` (749), `DOT` (650), `HPD` (155), `DEP` (153)
- **High `Resolution Hours` (`> 720 hrs` / 30 days):** **5,851 rows (2.55%)**; **`> 1,000 hrs`:** **1,428 rows (0.62%)**; max = **1,470.59 hrs** (median = **44.43 hrs**, IQR = **4.82–163.61 hrs**)
- **Non-NYC Zip Codes (`< 10001` or `> 11697`):** **46 rows (0.02%)**
- **Missing `Resolution Summary`:** **9,679 rows (4.22%)** — highest in `In Progress` status (**42.69%**) and agencies `EDC` (**100.00%**), `OOS` (**55.91%**), `DPR` (**26.46%**), `DOHMH` (**14.10%**), `DSNY` (**12.39%**)
- **Unspecified / Unknown labels:** `Channel = Unknown/Other` (**23,893**, 10.43%), `Community Board = Unspecified*` (**4,019**, 1.75%), `Borough = Unspecified` (**398**, 0.17%), `Status = Unspecified` (**21**, 0.01%)
- **Overlapping category labels:** e.g., `Location Type` (`Residential Building` 82,161 vs `Residential Building/House` 10,841 vs `Residential` 1,346; `3+ Family Apt. Building` vs `3+ Family Apartment Building`; `Street/Sidewalk` vs `Street` vs `Sidewalk`) and `Complaint Type` (`Noise` vs `Noise - Residential`, etc.).

#### 2.4 Potential Cleaning Decisions (to decide before Slide 2 analysis)
1. **Do not drop** open/non-closed rows (`28,863` missing `Closed Date`/`Resolution Hours`) — keep for volume and closure-rate metrics, filter to `Status == 'Closed'` only for speed metrics.
2. **Keep** `0.00`-hour closures in headline closure rates, and report both **with and without** zero-hour records (or use **median/IQR**) when comparing agency speed (`DOB`/`DOT`).
3. **Retain** near-exact duplicates (`3,093`) in volume metrics unless verified as system duplicates (or test sensitivity).
4. **Standardize/group** overlapping `Location Type` and `Complaint Type` labels only when cross-agency comparisons require unified buckets, documenting the mapping.
5. **Convert** `Zip Code` to zero-padded 5-character string (fixing `float64` `.0`), and keep `Unspecified`/`Unknown` as explicit categories rather than imputing.
6. **Always apply `Sample Weight`** (`4` for NYPD, `1` for others) for total/share volume estimates, and leave unweighted for within-NYPD speed/closure rates.

---

### Section 3 – Overall Operational Performance
Executed in `civicline_analysis.ipynb` (establishing the baseline across volume, closure rate, resolution speed, and backlog age).

#### 3.1 Request Volume & Status Distribution
| Status | Raw Count | Raw Share (%) | Weighted Count | Weighted Share (%) |
| :--- | ---: | ---: | ---: | ---: |
| `Closed` | 200,309 | 87.41% | 318,287 | 91.68% |
| `Open` | 13,929 | 6.08% | 13,929 | 4.01% |
| `In Progress` | 13,315 | 5.81% | 13,315 | 3.84% |
| `Assigned` | 1,479 | 0.65% | 1,479 | 0.43% |
| `Pending` | 119 | 0.05% | 119 | 0.03% |
| `Unspecified` | 21 | 0.01% | 27 | 0.01% |
| **Total** | **229,172** | **100.00%** | **347,156** | **100.00%** |

#### 3.2 Closure Rate vs. Resolution Speed (Closed Requests)
- **Overall Closure Rate:** **91.68% weighted** (`318,287 / 347,156`) vs **87.41% raw** (`200,309 / 229,172`).
- **Resolution Time (`Resolution Hours`, Closed only):**
  | Metric | Unweighted (Hours) | Weighted (Hours) |
  | :--- | ---: | ---: |
  | Mean | 128.02 | 81.60 |
  | Median (P50) | 44.43 | 6.24 |
  | P75 | 163.61 | 72.97 |
  | P90 | 389.36 | 258.33 |
- *Key insight:* NYPD's 4× sample weight shifts citywide weighted median resolution from **44.43 hrs** down to **6.24 hrs** and lifts closure rate by **+4.27 pp** (only 2 raw NYPD rows are non-closed).

#### 3.3 Outstanding Requests & Backlog Age (as of `2026-12-03 00:00:00`)
- **Total Outstanding:** **28,863 raw** / **28,869 weighted** (`8.32%` weighted), led by `Open` (**48.25%**) and `In Progress` (**46.12%**).
- **Overall Backlog Age:** Min **32.01 days**, Mean **45.80 days**, Median **44.58 days**, P75 **53.26 days** (`53.27` weighted), P90 **58.43 days**, Max **63.00 days**.
- **By Status (Median Age):** `Unspecified` (**54.02d**, n=21), `Assigned` (**48.35d**, n=1,479), `In Progress` (**47.21d**, n=13,315), `Open` (**43.39d**, n=13,929), `Pending` (**42.27d**, n=119).

---

### Section 4 – Geographic Analysis
Executed in `civicline_analysis.ipynb` across Borough, Community Board, and ZIP Code levels.

#### 4.1 Borough Comparison
| Borough | Raw Vol | Weighted Vol | Wt Share | Wt Closure Rate | Outstanding Wt | Wt Median Hrs | Unwt Median Hrs |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `Brooklyn` | 72,794 | 114,230 | 32.90% | 92.00% | 9,136 (8.00%) | 5.76 | 48.08 |
| `Queens` | 48,450 | 80,382 | 23.15% | 90.88% | 7,328 (9.12%) | 4.02 | 29.31 |
| `Manhattan` | 53,649 | 74,886 | 21.57% | 90.59% | 7,049 (9.41%) | 6.92 | 39.18 |
| `Bronx` | 45,016 | 64,855 | 18.68% | 94.23% | 3,743 (5.77%) | 14.41 | 58.59 |
| `Staten Island` | 8,865 | 12,405 | 3.57% | 88.32% | 1,449 (11.68%) | 10.08 | 35.16 |
| `Unspecified` | 398 | 398 | 0.11% | 58.79% | 164 (41.21%) | 45.35 | 45.88 |

#### 4.2 Community Board Highlights (59 valid boards: non-Unspecified & Raw >= 500)
- **Top 5 by Weighted Volume:** `01 Brooklyn` (10,585), `12 Manhattan` (9,970), `01 Queens` (9,795), `03 Manhattan` (8,857), `05 Brooklyn` (8,771).
- **Bottom 5 by Closure Rate (59 valid boards):** `02 Staten Island` (86.68%), `06 Manhattan` (86.82%), `01 Queens` (86.82%), `03 Staten Island` (86.92%), `11 Queens` (87.27%).
- **Highest Backlog (Weighted Outstanding):** `01 Queens` (1,291), `12 Manhattan` (969), `03 Brooklyn` (753), `10 Manhattan` (721), `01 Brooklyn` (679).
- **High Volume + Slow Resolution (`>= P75` on both: Vol >= 7,014 & Wt Median >= 13.78 hrs):** `14 Brooklyn` (7,826 / 15.68h), `10 Manhattan` (7,440 / 29.04h), `17 Brooklyn` (7,418 / 22.51h), `04 Bronx` (7,222 / 21.46h), `05 Bronx` (7,093 / 23.48h).
- **Special/Excluded Airport Clusters:** `83 Queens` (JFK: 450 requests, **19.11% closed**, 86.06h median) and `80 Queens` (LaGuardia: 157 requests, **29.94% closed**, 94.38h median).

#### 4.3 ZIP Code Highlights (245 unique ZIPs; 163 active with Raw >= 300)
- **Concentration:** Top 10 ZIPs = **13.49%**, Top 20 = **24.36%**, Top 50 = **51.09%** of weighted volume. Top 3 ZIPs: `11226` (6,637), `10002` (4,881), `10457` (4,813).
- **Lowest Closure (Active ZIPs):** `11430` (JFK, **22.22%**, 62% Taxi Complaint), `11103` (Astoria, **75.77%**, 754 open), `11426` (**78.79%**), `11369` (**82.76%**), `10016` (**84.60%**).
- **Slowest Active ZIPs (Wt Median Hrs):** `10037` (91.11h), `11430` (71.32h), `10039` (51.36h), `11213` (41.53h), `11212` (37.36h) — residential slow ZIPs are led by `Heat/Hot Water`, whereas fastest ZIPs (`10004` 0.72h, `10002` 0.79h, `10007` 0.80h) are led by `Vendor Enforcement` / `Traffic`.
- **Unusual Clusters:** `10000` (44 wt) + 17 single-row non-NYC ZIPs (all `Borough = Unspecified`, mostly 731–848h).

#### 4.4 Volume vs. Service Outcomes
- **High-volume areas do NOT consistently perform worse:**
  - Volume vs. Closure Rate (Spearman `r`): Borough `+0.400`, Community Board `+0.122`, ZIP `+0.319`.
  - Volume vs. Weighted Median Hours (Spearman `r`): Borough `-0.800`, Community Board `-0.087`, ZIP `+0.089`.
- Disparities reflect **complaint/agency mix** and **localized bottlenecks** (e.g., `01 Queens`, `10 Manhattan`, Staten Island, JFK/`11430`) rather than raw request load alone.

---

### Section 5 – Complaint and Agency Analysis
Executed in `civicline_analysis.ipynb` across Complaint Types, Descriptors, Agencies, and three interaction matrices (`Agency × Complaint Type`, `Agency × Borough`, `Complaint Type × Borough`).

#### 5.1 Complaint Type Findings (170 types; 83 with Raw >= 200)
- **Top 5 by Weighted Volume:** `Illegal Parking` (59,448 / 17.12%), `Noise - Residential` (35,004 / 10.08%), `Heat/Hot Water` (26,445 / 7.62%), `Blocked Driveway` (17,588 / 5.07%), `Noise - Street/Sidewalk` (16,924 / 4.88%) — together **44.77%** of citywide volume.
- **High-Volume (`>= 1,000` wt) + Low-Closure (`< 85%`) Backlog Drivers:**
  - `Unsanitary Condition` (`HPD`, 14,343 vol, 85.27%, 2,113 open, 214.55h median) and `Heat/Hot Water` (`HPD`, 26,445 vol, 89.73%, 2,717 open) lead raw open counts among top complaints.
  - Sub-85% high-volume bottlenecks: `For Hire Vehicle Complaint` (1,765 vol, **1.19%** closed, 1,744 open), `Overgrown Tree/Branches` (2,007 vol, **27.55%**, 1,454 open), `General` (`HPD`, 4,894 vol, **72.31%**, 1,355 open), `Street Light Condition` (`DOT`, 4,932 vol, **74.17%**, 1,274 open), `Building/Use` (`DOB`, 1,813 vol, **30.83%**, 1,254 open), `Food Establishment` (`DOHMH`, 1,355 vol, **14.69%**, 1,156 open, **1,053.49h** median), `Root/Sewer/Sidewalk Condition` (`DPR`, 1,042 vol, **2.11%**, 1,020 open, 667.65h median).
- **Descriptor-level Splits:**
  - `Heat/Hot Water`: `Entire Building` (18,762 vol, **86.34%** closed, **2,562 open** = 94.3% of Heat backlog) vs `Apartment Only` (7,683 vol, **97.98%** closed, 155 open).
  - `Unsanitary Condition`: `Garbage/Recycling Storage` (**73.43%**), `Pests` (**82.36%**, 248.38h) vs `Mold` (**96.84%**).

#### 5.2 Agency Performance & Backlog Concentration
| Agency | Wt Vol | Wt Share | Wt Closure | Backlog Wt | Backlog Share | Wt Median Hrs | Wt P90 Hrs |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `NYPD` | 157,312 | 45.31% | 99.99% | 8 | 0.03% | 1.34 | 6.64 |
| `HPD` | 80,279 | 23.12% | 86.55% | 10,794 | 37.39% | 106.00 | 477.31 |
| `DSNY` | 27,354 | 7.88% | 98.52% | 405 | 1.40% | 43.46 | 143.13 |
| `DOT` | 22,071 | 6.36% | 89.95% | 2,219 | 7.69% | 84.39 | 351.15 |
| `DEP` | 17,626 | 5.08% | 94.96% | 889 | 3.08% | 39.06 | 251.97 |
| `DPR` | 10,323 | 2.97% | 51.54% | 5,003 | 17.33% | 208.84 | 794.82 |
| `DOB` | 9,621 | 2.77% | 69.94% | 2,892 | 10.02% | 79.63 | 733.45 |
| `DHS` | 8,101 | 2.33% | 99.98% | 2 | 0.01% | 4.54 | 23.98 |
| `DOHMH` | 7,864 | 2.27% | 63.80% | 2,847 | 9.86% | 165.94 | 823.17 |
| `TLC` | 3,497 | 1.01% | 20.39% | 2,784 | 9.64% | 73.73 | 477.55 |
| `DCWP` | 2,081 | 0.60% | 88.80% | 233 | 0.81% | 464.74 | 806.46 |
| `EDC` | 526 | 0.15% | 0.00% | 526 | 1.82% | — | — |
| `OOS` | 474 | 0.14% | 44.09% | 265 | 0.92% | 259.14 | 1,082.16 |
| `OTI` | 27 | 0.01% | 92.59% | 2 | 0.01% | 450.85 | 755.82 |

- **Top 4 Backlog Agencies (`HPD`, `DPR`, `DOB`, `DOHMH`)** hold **74.60%** of all citywide open requests (`21,536 / 28,869`); adding `TLC` and `DOT` covers **91.93%**.
- **Comparable Noise Category:** `NYPD` closes 6 noise types at **99.99%+** in **0.94–1.22h**; `DEP` closes `Noise` at **98.41%** in **72.90h**; `EDC` closes `Noise - Helicopter` at **0.00%**.

#### 5.3 Hidden Problems Uncovered by Interactions
- **`Agency × Complaint Type`:** `DOT` looks strong at **89.95%**, yet `Street Light Condition` drops to **74.17%** (**-15.78 pp**, 239.62h, 57.4% of DOT's backlog). Similarly `DOHMH`'s `Food Establishment` (**14.69%**, -49.11 pp), `DOB`'s `Building/Use` (**30.83%**, -39.11 pp), and `DPR`'s `Root/Sewer/Sidewalk Condition` (**2.11%**, -49.43 pp).
- **`Agency × Borough`:** `DOT` drops to **68.28%** closure in Staten Island (vs 89.85%–93.35% elsewhere); `DPR` drops to **33.05%** closure in Queens and slows to **315.43h** median in Brooklyn; `DOB` slows to **302.67h** median and **57.46%** closure in Staten Island.
- **`Complaint Type × Borough`:** Despite **Bronx** having the highest aggregate closure rate (**94.23%**), `Heat/Hot Water` in **Bronx** has the **worst** closure rate (**82.87%** vs 91.09%–98.81% elsewhere). Conversely, `Unsanitary Condition` (**76.10%**) and `Plumbing` (**80.13%**) underperform in **Manhattan**, and `Street Condition` underperforms in **Brooklyn** (**89.86%** closure, **74.15h** median vs 20–41h elsewhere).

---

### Section 6 – Reporting Channel and Time Analysis
Executed in `civicline_analysis.ipynb` (October 2026 only — no seasonal claims).

#### 6.1 Reporting Channel Comparison
| Channel | Raw Vol | Wt Vol | Wt Share | Wt Closure | Backlog Wt | Wt Median Hrs | Wt P90 Hrs | Top Drivers |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| `Online` | 127,748 | 194,564 | 56.05% | 92.08% | 15,416 | 6.46 | 283.42 | `Illegal Parking` (15.1%), `Noise - Residential` (12.1%) |
| `Mobile` | 27,204 | 66,282 | 19.09% | 96.97% | 2,010 | 2.06 | 42.50 | `Illegal Parking` (39.2%), `Noise - Street/Sidewalk` (10.5%) |
| `Phone` | 50,327 | 62,393 | 17.97% | 89.34% | 6,652 | 28.55 | 338.19 | `Heat/Hot Water` (12.0%), `Noise - Residential` (7.5%) |
| `Unknown` | 23,856 | 23,880 | 6.88% | 79.94% | 4,791 | 57.37 | 533.23 | `Street Light` (20.7%), `Gen. Constr./Plumbing` (15.7%) |
| `Other` | 37 | 37 | 0.01% | 100.00% | 0 | 949.34 | 1,277.66 | Housing (`Water Leak` 21.6%, `Plumbing` 16.2%) |

- **Status & Channel Linkage:** `Unknown` accounts for virtually all `Assigned` (6.19% of `Unknown`) and `Pending` (0.50%) statuses and carries a 13.13% `Open` rate—reflecting automated/agency/infrastructure intake (DOT/DOB) rather than resident self-reporting.
- **Borough-wise Channel Adoption (Row %):**
  - **Manhattan** leads `Online` (**60.03%**; lowest `Phone` at **14.78%**).
  - **Bronx** has the highest `Phone` reliance (**23.29%** vs 14.78% Manhattan).
  - **Staten Island** has the lowest `Mobile` adoption (**10.62%** vs 20.44% Brooklyn / 20.55% Queens) and highest `Unknown` share among named boroughs (**12.67%**).

#### 6.2 Time Patterns (October 2026)
- **Day of Month:** Daily weighted volume averaged **11,199** (min **7,817** on Oct 11; max **13,124** on Oct 19). Closure rates fell from **92%–95%** in early October (Oct 1–10) to **88.65%–90.27%** during Oct 19–30 (late-month surge + shorter runway to Dec 3).
- **Day of Week:** Volume peaked **Friday (57,267 / 16.50%)** and **Thursday (56,316 / 16.22%)**; lowest **Sunday (38,618 / 11.12%)**. Aggregate weekend requests closed faster (**3.51h** Sat / **4.76h** Sun vs **8.94h–10.25h** Mon–Wed) due to NYPD weekend noise/parking mix, while within agencies **`DSNY` (+73%: 33.21h → 57.40h)** and **`DEP` (+165%: 25.94h → 68.62h)** slowed down on weekends.
- **Hour of Day & Complaint Shifts:**
  - Daytime peaks at **09:00–13:00** (max **10:00** at 21,613 wt / 6.23%) alongside a **21:00–22:00 evening peak** (17,817 at 22:00).
  - **Morning (`06–11`):** `Illegal Parking` (19.0%, peak 08:00), `Heat/Hot Water` (10.0%, peak 08:00). **Afternoon (`12–17`):** `Illegal Parking` (15.1%), `Unsanitary Condition` (5.5%, peak 11:00) — slowest period overall (**19.75h** median, **89.19%** closed). **Evening (`18–23`) & Late Night (`00–05`):** `Noise - Residential` (peaks **22:00**) and `Noise - Street/Sidewalk` dominate (**2.54h–3.00h** median, **93.31%–94.95%** closed).

---

### Section 7 – Independent Insight Discovery
Executed in `civicline_analysis.ipynb` (strictly weighted, closed-only resolution stats, mix-adjusted comparisons).

1. **The "Closure Illusion" (Resolution Summary Analysis):**
   - Out of **318,287** weighted closed requests, **36.73% (116,922)** ended with **no violation/condition observed** (`NYPD`: 67.45%, `DSNY`: 26.30%, `DEP`: 22.01%), **3.40% (10,830)** with **no access gained** (`HPD`: 15.58%, plus 10,176 HPD `"unable to complete"` and 5,488 NYPD `"unable to gain entry"`), **3.03% (9,658)** as **duplicates** (`DEP`: 22.36%, `HPD`: 7.94%), and **0.11% (349)** marked `Closed` while summaries state conditions remain open.
   - `NYPD` observed a criminal violation in only **20,504** weighted requests (**6.44%** of all citywide closed requests / **13.03%** of NYPD closures).

2. **Volume vs. Effort & Backlog Decoupling:**
   - `NYPD` handles **45.31%** of volume yet only **1.69%** of total weighted resolution-hours (`438k` hrs) and **0.03%** of backlog (`8` open).
   - `HPD` handles **23.12%** of volume yet absorbs **50.60%** of total resolution-hours (`13.14M` hrs) and **37.39%** of backlog (`10,794` open).
   - `DPR`, `DOB`, `DOHMH`, and `TLC` represent only **9.02%** of volume yet hold **46.85%** of citywide backlog (`13,526 / 28,869`).

3. **Aging Trap in Parks & Regulatory Backlogs:**
   - Although `HPD` has the largest backlog, it is relatively fresher (`43.46d` median age, `24.83% > 50d`). `DPR` (`5,003` open, **49.33d** median, **47.07% > 50d**), `EDC` (`526` open, **48.34d**, **43.73% > 50d**), and `TLC` (`2,784` open, **46.44d**, **38.15% > 50d**) accumulate the oldest stalled queues (led by `Overgrown Tree/Branches` at `50.29d` and `Dead/Dying Tree` at `50.26d`).

4. **Two Distinct Geographic Regimes + 3 "Super-Burden" Boards:**
   - Across the 59 valid Community Boards, street/infrastructure workloads (`DOT`, `DSNY`, `DPR`, `DEP`) strongly co-occur (`Spearman r = 0.47 to 0.80`), while `HPD` correlates **negatively** with `DOT` (`r = -0.51`), `DPR` (`r = -0.34`), and `DSNY` (`r = -0.28`).
   - Three boards—**`01 Brooklyn`, `01 Queens`, and `12 Queens`**—sit in the **top quartile for 5 of 6 major agencies simultaneously**.

5. **Batch Timestamping & Workflow Status Silos:**
   - `DOB` closes **88.88%** of closed requests at exact **`00:00:00` midnight** (`11.13%` / 749 rows at `0.00` hrs); `DEP` closes **91.75%** and `DOT` closes **50.14%** on exact `:00` seconds (DOT has 650 zero-hour closures).
   - Agencies use mutually exclusive open statuses: `HPD` (`13.45%`) uses only `Open`; `DPR` (`48.46%`), `DOHMH` (`36.20%`), `TLC` (`79.61%`), and `EDC` (`100%`) use only `In Progress`; `DOB` splits `Open`/`Assigned`; `DOT` uses `Assigned`/`Pending`.

6. **Channel Lock-In & Mix-Adjusted Channel Parity:**
   - `Street Light Condition`, `Building/Use`, `General Construction/Plumbing`, and `Traffic Signal Condition` are **100% `Channel = Unknown`** (`Graffiti` 93.9%); `Derelict Vehicles` is **100% `Phone`**; `Panhandling` is **94.6% `Mobile`**.
   - Within the *same* complaint type (`Illegal Parking`, `Noise - Residential`, `Unsanitary Condition`, `Heat/Hot Water`), resolution speed and closure rates across `Online`, `Mobile`, and `Phone` are virtually identical—proving aggregate channel speed differences are **driven by complaint routing, not channel prioritization**.

---

### Section 8 – Phase 2: Insight Validation & Prioritization
Executed in `civicline_analysis.ipynb` to validate findings against snapshot bias, complaint mix, text-classification accuracy, and timestamp batching.

#### 8.1 Task 1 – Backlog Prioritization Matrix
- **6 Tier 1 Critical Agencies** hold **91.93%** (`26,539 / 28,869`) of all citywide backlog:
  - `HPD` (10,794 / 37.39% share / 86.55% closed / 43.46d median age)
  - `DPR` (5,003 / 17.33% share / 51.54% closed / **49.33d** median age, **47.07% > 50d**)
  - `DOB` (2,892 / 10.02% / 69.94% / 44.56d)
  - `DOHMH` (2,847 / 9.86% / 63.80% / 45.60d)
  - `TLC` (2,784 / 9.64% / **20.39%** / 46.44d, 38.15% > 50d)
  - `DOT` (2,219 / 7.69% / 89.95% / 44.20d)
- **Top 15 `Agency × Complaint Type` bottlenecks** (`Wt Vol >= 500 & Backlog >= 200`) account for **67.12%** of total citywide backlog (all 31 qualifying pairs = **89.48%**).

#### 8.2 Task 2 – Validated Resolution Summary & Timestamp Audit
- **Validated Closed Outcome Buckets (`318,287` weighted closed requests):**
  - `No Violation / Condition Not Observed`: **47.04%** (`149,732` — `NYPD` **81.29%**, `DOB` **47.72%**, `DEP` **34.56%**, `DHS` **34.23%**, `DSNY` **26.30%**)
  - `Documented Inspection / Action / Resolution`: **33.28%** (`105,918` — `NYPD` **13.37%**, Non-NYPD **52.73%**)
  - `No Access / Unable to Complete`: **8.56%** (`27,259` — `HPD` **30.23%**, `DOB` **11.09%**, `NYPD` **3.49%**)
  - `Administrative / Generic / Redirect`: **6.47%** (`20,604` — `DHS` **49.35%**, `DOT` **42.62%**, `DOB` **16.18%**)
  - `Duplicate / Prior Complaint`: **3.53%** (`11,242` — `DEP` **23.60%**, `DOHMH` **22.88%**, `HPD` **7.94%**)
  - `Missing Summary`: **1.00%** (`3,183` — `DSNY` **11.54%**)
  - `Contradictory (Says Still Open)`: **0.11%** (`349` — `HPD` **0.50%**)
- **Timestamp Batching Audit:** `Created Date` is `0.00%` midnight (`0.02%` DOT), whereas `DOB` closes **88.88%** at exact `00:00:00` midnight (`11.13%` at `0.00` hrs), `DEP` closes **91.75%** on `:00` seconds, and `DOT` closes **50.14%** on `:00` seconds — confirming administrative batch-logging rather than real-time completion timestamps.

#### 8.3 Task 3 – NYPD/Non-NYPD Split, Fixed-Maturity Cohorts & Mix-Adjusted Validation
- **NYPD vs. Non-NYPD Speed Split:** Citywide weighted median (`6.24h`) masks a bimodal split: **`NYPD`** (`45.31%` vol, `99.99%` closed) has a **`1.34h`** median (`6.64h` P90), while **`Non-NYPD`** (`54.69%` vol, `84.80%` closed) has a **`71.68h` (~3.0 days)** median (`207.87h` P75, `448.11h` P90).
- **Snapshot Bias Eliminated (7d / 14d / 30d Fixed Maturity):** Comparing `Oct 1–7` vs `Oct 22–31`, 7-day (`77.38%` vs `78.43%`), 14-day (`85.39%` vs `85.11%`), and 30-day (`90.81%` vs `89.52%`) closure rates are virtually flat—confirming late-October snapshot lag (`93.44%` vs `90.33%`) was an observation-window artifact. Meanwhile `DCWP` closes only `46.71%` by Day 30 vs `88.80%` by Dec 3 (`464.74h` median).
- **Bronx `Heat/Hot Water` Holds Under Both Maturity & Descriptor Controls:** Bronx lags every borough at 14-day/30-day maturity (`82.87%` vs `91.09%–98.81%`) AND within both `Entire Building` (**77.92%** vs 88.35%–96.67%) and `Apartment Only` (**94.57%** vs 99.11%–100.00%).







