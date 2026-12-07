# Spotify Wrapped Analytics Dashboard (Power BI)

An end-to-end interactive Power BI business intelligence dashboard inspired by **Spotify Wrapped**, integrating historical global streaming performance with granular track-level audio features.

## 📊 Dataset & Integration Architecture

* **Fact_Tracks (Spotify Tracks Catalog):** **89,740 unique tracks** deduplicated strictly by `track_id` to preserve distinct audio versions (Original, Remix, Remastered) along with full acoustic metadata (`danceability`, `energy`, `valence`, `tempo`, `loudness`, `track_genre`).
* **Fact_Streams (Most Streamed Spotify Songs):** **948 unique songs** totaling **487.23B streams**, enriched with release timelines and cross-platform chart metrics (`in_spotify_playlists`, `in_apple_charts`, `in_shazam_charts`).
* **Order-Invariant Entity Resolution (`_match_key`):** Engineered a normalized composite key combining cleaned lowercase track titles (stripping version/feature suffixes such as `" -"`, `"(w"`, `"(r"`, `"(fe"`) with alphabetically sorted artist lists (`List.Sort`). This resolves artist-order discrepancies across sources without duplicating stream counts.
* **Cross-Dataset Coverage:** Successfully matched **341 distinct tracks (36.0%)** across both datasets via a popularity-prioritized lookup table (`_Lookup_Tracks`) while maintaining a clean Star Schema (`Dim_Artists`, `Dim_Genres`, `Dim_Date`).

## 🏗️ Data Model (Star Schema)

* **Fact Tables:** `Fact_Tracks` (89,740 rows), `Fact_Streams` (948 rows)
* **Dimension Tables:**
  * `Dim_Artists` — Unified unique artist bridge connecting both fact tables (`1:*` single-direction filtering).
  * `Dim_Genres` — Normalized genre dimension filtering `Fact_Tracks`.
  * `Dim_Date` — Full calendar table (`CALENDAR`) supporting Year, Month, Quarter, and Decade slicing on `Fact_Streams[Release Date]`.
* **Measures:** Centralized in a dedicated `_Measure` table (Total Streams, Avg Popularity, Matched Songs, Match Rate %, Track Count, Audio Feature Averages).

## 🤝 Team Workflow & Handoff Protocol

1. **Sequential Editing:** Only one teammate edits `Spotify_Wrapped_Dashboard.pbix` at a time to prevent binary merge conflicts.
2. **No Source Refresh Required:** All cleaned tables and relationships are embedded inside the `.pbix` package; teammates build visuals directly in **Report View** without triggering a Power Query refresh.
3. **Commit Convention:** Push updated `.pbix` versions with clear page-level commit messages (e.g., `feat: add Audio Features & Genre analysis page`).
