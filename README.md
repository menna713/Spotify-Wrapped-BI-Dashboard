# 🎧 Spotify Data Wrapped — End-to-End Business Intelligence Dashboard

An interactive Power BI dashboard inspired by the **Spotify Wrapped** visual aesthetic. This project integrates two real-world Spotify datasets using a clean **Galaxy/Star Schema** architecture to analyze streaming performance across decades, track popularity, artist collaborations, and audio characteristics.

---

## 📊 Datasets & Integration Strategy

1. **Spotify Tracks Dataset (`Fact_Tracks`):** Contains audio features, popularity scores, explicit flags, and genre classifications across ~114,000 raw records.
2. **Most Streamed Spotify Songs (`Fact_Streams`):** Contains historical streaming metrics (487.23B total streams), release dates, and chart appearances across 948 top-performing tracks.

### Data Cleaning & Entity Resolution Pipeline (Power Query)
* **Deduplication & Track Normalization:** Stripped parenthetical and hyphenated release suffixes (e.g., `(Remastered)`, `- Radio Edit`, `(feat. ...)`) and standardized casing/whitespace. Retained the highest-popularity version per unique `(Track, Main Artist)` pair, reducing `Fact_Tracks` from `114,000` raw rows $\rightarrow$ `89,740` unique IDs $\rightarrow$ **`78,730` unique tracks**.
* **Artist Parsing:** Extracted `main_artist` for dimensional modeling and engineered a clean `final_artist` format (`Main Artist feat. Featured Artist`) alongside `artist_count` and `has_featured_artist` flags.
* **Cross-Dataset Integration:** Executed a Left Outer Merge between `Fact_Streams` (948 rows) and `Fact_Tracks` (78,730 rows) on normalized track and artist keys, achieving **`343` exact unique track matches (36.2%)** without row inflation.

---

## 🗂️ Data Model Architecture (Star / Galaxy Schema)

* **Fact Tables:**
  * `Fact_Tracks` (78,730 rows — track-level popularity, genres, and acoustic attributes)
  * `Fact_Streams` (948 rows — song-level streaming totals and release dates)
* **Dimension Tables:**
  * `Dim_Artists` (17,631 unique normalized main artists — Conformed Dimension filtering both fact tables)
  * `Dim_Genres` (113 active music genres linked to `Fact_Tracks`)
  * `Dim_Date` (Generated via DAX `CALENDAR` / `DISTINCT` from release dates with `Year`, `Month`, `Quarter`, and `Decade` attributes linked to `Fact_Streams`)

---

## 📈 Dashboard Pages & Team Workflow

* **Page 1 — Executive Overview (Completed):**
  * **Core KPIs:** Total Songs (`78.73K`), Total Artists (`17.63K`), Total Genres (`113`), Total Streams (`487.23B`), Avg Popularity (`35.40`), and Matched Songs (`343`).
  * **Key Analytical Question:** *How have total streams evolved across decades?* (Answered via decade-level trend analysis highlighting the dominance of 2010s and 2020s releases with over 440B combined streams, alongside top unique genre retention).
* **Page 2 — Genre & Popularity Deep Dive**
* **Page 3 — Audio Features & Acoustic Profile**
* **Page 4 — Top Artists, Collaborations & Era Trends** 
* **Page 5 — Cross-Dataset Correlation (Streams vs. Popularity & Audio)** 
