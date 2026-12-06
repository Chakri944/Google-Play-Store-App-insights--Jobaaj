# Google Play Store App Insights (Power BI)

## 📌 Project Overview
An interactive Power BI analytics dashboard designed to uncover key performance drivers, category demand, pricing dynamics, and update trends across the Google Play Store ecosystem.

- **Dataset:** Google Play Store Apps (`googleplaystore.csv`)
- **Scope Analyzed:** 500 Unique Apps | 13.32 Billion Total Installs | 552M Total Reviews
- **Tools Used:** Power BI Desktop, Power Query, DAX

---

## 📊 Key Dashboard Metrics
| Metric | Value |
| :--- | :--- |
| **Total Unique Apps** | 500 |
| **Average User Rating** | 4.24 / 5.0 |
| **Median User Rating** | 4.30 / 5.0 |
| **Total Installs** | 13.32 Billion |
| **Total Reviews** | 552 Million |
| **Free vs. Paid Split** | 459 Free (91.8%) / 41 Paid (8.2%) |
| **Apps Updated in 2018** | 345 Apps (69.0%) |

---

## 💡 Solution Guide: Business Questions & Insights

### Basic-Level Analysis
1. **Average Rating of Apps:** **4.24** across the 500 analyzed apps, establishing a strong quality benchmark.
2. **Unique Categories:** **19 distinct categories** are represented, spanning from `COMMUNICATION` to `PERSONALIZATION`.
3. **Distribution of App Sizes:** Apps whose size **Varies with device** dominate total volume (~6.8B installs), followed by **10–25 MB** (~2.6B), **50–100 MB** (~1.7B), **<10 MB** (~1.1B), and **25–50 MB** (~1.0B).
4. **Free vs. Paid Apps:** **459 Free apps (91.8%)** vs. **41 Paid apps (8.2%)**, confirming a freemium-dominated market.
5. **Most Common Content Rating:** **Everyone** (~275 apps), followed by **Teen** (~90), **Everyone 10+** (~80), and **Mature 17+** (~55).
6. **Top 5 Most Installed Apps:** Visualized in the App-level bubble plot (`Sum of Reviews, Avg Rating, and Total Installs by App`), led by flagship Communication and Social applications exceeding 1B+ installs.
7. **Apps with Rating ≥ 4.0:** Across every install tier (`<=1K` through `10M+`), average ratings cluster tightly between **4.1 and 4.3**, showing the vast majority of apps meet or exceed the 4.0 threshold.
8. **Average Reviews (Free vs. Paid):** Total engagement reaches **552M reviews**, overwhelmingly driven by Free apps due to lower adoption friction and wider user reach.
9. **Average App Size by Category:** Lighter utility and personalization apps cluster under 25 MB, while feature-rich games and media apps drive the 50–100 MB and device-dependent buckets.
10. **Apps Last Updated in 2018:** **345 apps (69%)** were updated in 2018, reflecting strong active maintenance.

---

### Medium-Level Analysis
1. **Correlation Between Installs and Rating:** Weak/flat—average ratings remain steady around **4.1–4.3** across all install tiers (`<=1K` to `10M+`), proving high download volume does not automatically inflate ratings.
2. **Highest-Rated Categories / Genres:** **Education; Education (4.80)**, **Personalization (4.80)**, **Strategy (4.60)**, **Arcade (4.50)**, and **Lifestyle (4.50)** achieve the highest average user satisfaction.
3. **Impact of Price on Average Rating:** Paid apps represent only **8.2% (41 apps)** of the dataset; users who pay upfront hold tighter expectations, keeping paid ratings competitive near the 4.24 benchmark.
4. **Ratings Across Content Ratings:** **Everyone** captures the largest app volume (~275 apps) while sustaining high overall user satisfaction.
5. **Genres with Most Apps Over 1M Installs:** High-install volume is heavily concentrated in **Communication** (~2.61B), **Social** (~2.49B), **Photography** (~1.24B), **Arcade** (1.00B), and **Video Players & Editors** (1.00B).
6. **Update Frequency Over Time:** App updates surged sharply year-over-year—from **~35 in 2016**, to **~120 in 2017**, to **~345 (69%) in 2018**.
7. **Impact of App Size on Installs:** Dynamically sized apps (**Varies with device**) capture over half of all installs (~6.8B). Among fixed sizes, lightweight **10–25 MB** apps (~2.6B) significantly outperform heavy **50–100 MB** apps (~1.7B).
8. **Highest-Reviewed Apps & Their Ratings:** Top-reviewed apps accumulate **60M–80M reviews** while maintaining strong ratings between **4.0 and 4.5**.
9. **Content Rating Distribution (Free vs. Paid):** Both Free
