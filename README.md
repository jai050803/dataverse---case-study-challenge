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
