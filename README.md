# 🎬 Netflix Content Analysis — SQL Case Study

> **Stack:** MySQL 8.0 · SQL (CTEs, Window Functions, Recursive Queries)  
> **Dataset:** [Netflix Movies and TV Shows — Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows)  
> **Author:** Kiran Garje | [GitHub](https://github.com/karangarje48)

---

## 📌 Project Summary

Performed end-to-end SQL analysis on **8,800+ Netflix titles** to uncover genre trends, regional content strategy, audience rating patterns, and year-over-year library growth. Translated raw content metadata into business-level insights on how Netflix has evolved its catalogue from 2008 to 2021.

**Resume Point:**  
*Performed SQL-based content analysis on Netflix data (8,800+ titles) to identify genre trends, regional distribution, and content growth patterns; leveraged CTEs and window functions to surface YoY growth rates and country-level freshness indices.*

---

## 📁 Project Structure

```
netflix_sql_project/
│
├── data/
│   └── netflix_titles.csv          # Source dataset (Kaggle)
│
├── sql/
│   ├── 01_setup.sql                # Table creation & data load
│   ├── 02_cleaning.sql             # Null handling, date parsing, duration extraction
│   ├── 03_time_trends.sql          # Content added per year/month, YoY growth
│   ├── 04_genre_analysis.sql       # Top genres, genre-type split, genre trends
│   ├── 05_regional_analysis.sql    # Top countries, India vs US, country-genre matrix
│   └── 06_advanced_insights.sql    # Duration stats, ratings, director leaderboard, freshness index
│
├── outputs/
│   └── key_findings.md             # Summary of all query results
│
└── README.md
```

---

## 🗃️ Dataset Overview

| Field        | Description                                  |
|--------------|----------------------------------------------|
| `show_id`    | Unique content identifier                    |
| `type`       | Movie or TV Show                             |
| `title`      | Content title                                |
| `director`   | Director name(s)                             |
| `cast`       | Lead cast (comma-separated)                  |
| `country`    | Production country/countries                 |
| `date_added` | Date added to Netflix (raw string)           |
| `release_year` | Original release year                      |
| `rating`     | Content rating (TV-MA, PG-13, etc.)          |
| `duration`   | Runtime in minutes (Movies) or seasons (TV)  |
| `listed_in`  | Genres (comma-separated)                     |
| `description`| Short synopsis                               |

**Rows:** ~8,807 | **Missing data:** director (30%), cast (10%), country (9%), date_added (0.1%)

---

## 🧹 Data Cleaning (02_cleaning.sql)

| Step | Action |
|------|--------|
| Date parsing | `STR_TO_DATE()` on `date_added` → extracted `year_added`, `month_added`, `month_name` |
| Null standardisation | Empty strings → `NULL` for director, cast, country, rating |
| Duration extraction | Split numeric value from "90 min" / "2 Seasons" using `SUBSTRING_INDEX()` |
| Quality check | Counted nulls per column to validate data integrity |

---

## 📊 Analysis Modules

### 1️⃣ Time Trends (03_time_trends.sql)

**Q1 — Content split:**  
Movies dominate at ~69.6% (6,131 titles); TV Shows at ~30.4% (2,676 titles).

**Q2 — Content added per year:**

| Year | Movies | TV Shows | Total |
|------|--------|----------|-------|
| 2016 | 378 | 74 | 452 |
| 2017 | 654 | 155 | 809 |
| 2018 | 1,020 | 310 | 1,330 |
| 2019 | 1,424 | 479 | 1,903 |
| 2020 | 1,236 | 436 | 1,672 |
| 2021 | 838 | 330 | 1,168 |

**Q3 — Monthly seasonality:**  
January, July, and October show the highest addition volumes — aligning with Q1 launches and post-summer / holiday content pushes.

**Q4 — YoY Growth (Window Function: LAG):**  
Peak growth: **+64% in 2018** (post-original content strategy). Slight pullback in 2020–21 likely due to COVID production delays.

---

### 2️⃣ Genre Analysis (04_genre_analysis.sql)

**Q5 — Top 15 genres:**

| Rank | Genre | Titles | Share |
|------|-------|--------|-------|
| 1 | International Movies | 2,752 | 19.4% |
| 2 | Dramas | 2,427 | 17.1% |
| 3 | Comedies | 1,674 | 11.8% |
| 4 | International TV Shows | 1,351 | 9.5% |
| 5 | Documentaries | 869 | 6.1% |
| 6 | Action & Adventure | 859 | 6.1% |
| 7 | TV Dramas | 763 | 5.4% |
| 8 | Children & Family Movies | 641 | 4.5% |
| 9 | Independent Movies | 610 | 4.3% |
| 10 | Thrillers | 577 | 4.1% |

**Q6 — Insight:** "International Movies" leads heavily in the Movie category; "International TV Shows" and "TV Dramas" dominate the TV side — highlighting Netflix's global content investment.

**Q7 — Genre trend (2015–2021):** International Movies showed the steepest rise from 2017 onward, consistent with Netflix's expansion into India, South Korea, and Latin America.

---

### 3️⃣ Regional Analysis (05_regional_analysis.sql)

**Q8 — Top 10 content-producing countries:**

| Rank | Country | Total | Movies | TV Shows |
|------|---------|-------|--------|----------|
| 1 | United States | 3,689 | 2,635 | 1,054 |
| 2 | India | 1,046 | 972 | 74 |
| 3 | United Kingdom | 806 | 529 | 277 |
| 4 | Japan | 741 | 317 | 424 |
| 5 | South Korea | 449 | 218 | 231 |
| 6 | Canada | 382 | 305 | 77 |
| 7 | Spain | 234 | 119 | 115 |
| 8 | France | 222 | 155 | 67 |
| 9 | Mexico | 159 | 130 | 29 |
| 10 | Egypt | 126 | 110 | 16 |

**Q9 — India vs US (YoY):** India's Netflix catalogue grew 8× from 2017 to 2020, reflecting aggressive Bollywood licensing.

**Q10 — Top genre per country:**
- US → Dramas, Comedies, Action & Adventure  
- India → International Movies, Dramas, Comedies  
- Japan → Anime Series, International TV Shows, TV Dramas  
- South Korea → International TV Shows, TV Dramas, Romantic TV Shows

**Q11 — Rating by country:** US skews TV-MA; India skews TV-14; Japan skews TV-MA due to anime.

---

### 4️⃣ Advanced Insights (06_advanced_insights.sql)

**Q12 — Avg movie duration by genre:**  
Classic Movies (112 min) and Stand-Up Comedy (63 min) sit at opposite ends. Genre-level runtime benchmarks useful for production budgeting.

**Q13 — TV Show seasons distribution:**  
~75% of TV Shows have just 1 season, suggesting Netflix evaluates new shows before multi-season commitment.

**Q14 — Release-to-Netflix gap:**  
- Movies: avg **4.2 years** between release and Netflix addition  
- TV Shows: avg **2.1 years** — faster pipeline for series

**Q15 — Rating distribution:**  
TV-MA (36%) and TV-14 (24%) dominate — Netflix targets adult and young-adult audiences primarily.

**Q16 — Prolific directors:**  
Rajiv Chilaka leads with 19 titles (children's content). Jan Suter and Marcus Raboy both feature prominently in comedy specials.

**Q17 — Freshness index:**  
South Korea (58% of titles added within 1 year of release) and Spain (52%) rank highest in freshness, reflecting recent investment in original/local productions.

---

## 🔑 Key Business Insights

1. **Netflix's biggest pivot was 2018** — content additions grew 64% YoY, matching the launch of major original productions.
2. **India is Netflix's #2 market by volume** — 94% of Indian content is Movies; TV Show investment is still nascent.
3. **International content dominates genre charts** — "International Movies" outnumbers every US-specific genre.
4. **1-season trap** — 75% of TV shows have only 1 season; renewal is selective.
5. **South Korean content is the freshest** — quick time-to-platform suggests priority licensing deals (Squid Game era effect).
6. **Adult-audience focus** — TV-MA + TV-14 together account for 60% of the library.

---

## 🛠️ SQL Concepts Used

| Concept | Applied In |
|---------|-----------|
| `WITH RECURSIVE` CTEs | Genre & country splitting (multi-value columns) |
| Window Functions (`LAG`, `ROW_NUMBER`, `SUM OVER`) | YoY growth, top-N per group, percentage share |
| `STR_TO_DATE`, `MONTHNAME` | Date field parsing |
| `SUBSTRING_INDEX`, `LOCATE` | String parsing for CSV fields |
| Aggregate functions + `HAVING` | Filtered group summaries |
| `CASE WHEN` pivoting | Movies vs TV Shows cross-tabs |
| Subqueries + `JOIN` | Country-genre matrix |

---

## ▶️ How to Run

```sql
-- 1. Set up database and load data
SOURCE sql/01_setup.sql;

-- 2. Clean and enrich
SOURCE sql/02_cleaning.sql;

-- 3. Run analysis modules in order
SOURCE sql/03_time_trends.sql;
SOURCE sql/04_genre_analysis.sql;
SOURCE sql/05_regional_analysis.sql;
SOURCE sql/06_advanced_insights.sql;
```

**Requirements:** MySQL 8.0+ (Recursive CTEs and window functions require v8.0)

---

## 📎 Dataset Source

[Netflix Movies and TV Shows — Kaggle (Shivam Bansal)](https://www.kaggle.com/datasets/netflix-shows)  
License: CC0 Public Domain

---

*Built as part of Kiran Garje's Data Analyst portfolio — [github.com/karangarje48](https://github.com/karangarje48)*
