# New Car Market Analysis 🚗📊

An end-to-end data analytics project that scrapes, cleans, and analyzes new-car listings from [CarWale.com](https://www.carwale.com/) to uncover pricing trends, fuel-type patterns, and feature-based insights across the current Indian new-car market.

**Author:** Abhijit Palai (MCA)
**Institution:** Innomatics Research Labs

---

## 📌 Problem Statement

Car buyers and analysts in India face a fragmented, unstructured landscape of new-car information. Prices, fuel types, engine specs, mileage, and ratings are scattered across brand pages and listing sites in inconsistent formats — making it difficult to compare options across brands, fuel types, and price segments without manual, page-by-page research.

This project solves that gap by scraping, cleaning, and analyzing new-car listings from CarWale.com to build one structured dataset that enables direct, data-driven comparison across the current new-car market.

## 🎯 Objective

- Scrape new-car listings across multiple brands, dynamically changing URLs per brand.
- Extract car name, brand, price, fuel type, transmission, engine, mileage, seating capacity, and user rating.
- Clean and structure the data using Pandas and Regular Expressions.
- Engineer new features from the raw scraped fields.
- Perform Exploratory Data Analysis (EDA) — univariate, bivariate, and multivariate.
- Answer 10 business questions and derive actionable insights and recommendations.

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Web Scraping | Python, `requests`, `BeautifulSoup` |
| Data Cleaning & Feature Engineering | `pandas`, `re` (Regular Expressions), `numpy` |
| Exploratory Data Analysis | `matplotlib`, `seaborn` |
| Notebook Environment | Jupyter Notebook |

## 📂 Repository Structure

```
New-car-data-webscraping-BeautifulSoup/
│
├── new_car_scraping.ipynb        # Web scraping notebook (brands → models → specs)
├── perform_eda.ipynb             # Data cleaning, feature engineering & EDA notebook
│
├── carwale_scraped_dataset.csv   # Raw scraped dataset
├── carwale_cleaned_dataset.csv   # Cleaned & feature-engineered dataset
│
├── New_Car_Market_Analysis.pptx  # Project presentation (business questions, insights, visuals)
│
└── README.md
```

## 🔍 Data Collection

- Dynamically discovers all car **brands** from CarWale's new-cars listing page.
- For each brand, dynamically scrapes every **model** URL.
- Visits each model's page and extracts specs from its "Compare with Similar Cars" table using stable HTML structure (not fragile, auto-generated CSS classes).
- Uses realistic HTTP headers and rate-limited requests throughout.

**Fields collected:** `car_name`, `brand`, `price`, `fuel_type`, `transmission`, `engine`, `mileage`, `power_bhp`, `seating_capacity`, `user_rating`.

## 🧹 Data Cleaning

- Removed currency symbols and converted `price` to numeric (₹ Lakh).
- Extracted numeric ranges (min/max/avg) from `engine`, `mileage`, and `power` fields using Regular Expressions — handling both single values and ranges (e.g. `"1199 to 1497 cc"`).
- Split `engine` into `engine_cc` (ICE) vs `battery_kwh` (EV) — since the same field meant two different things depending on fuel type.
- Handled missing values (e.g. discontinued/unlaunched models with no comparable specs) and removed duplicates.
- Standardized categorical fields (`fuel_type`, `transmission`) and converted `user_rating` to float.

## ⚙️ Feature Engineering

- `engine_cc` / `battery_kwh` — separated ICE engine size from EV battery capacity.
- `mileage_kmpl` / `range_km` — separated ICE mileage from EV range.
- `price_segment` — Budget vs Premium, split at median price.
- `powertrain` — EV vs ICE classification.
- `price_per_bhp` — value-for-power indicator.

## 📊 Exploratory Data Analysis

- **Univariate:** price distribution, brand counts, fuel type & transmission distribution, rating distribution.
- **Bivariate:** price vs brand/fuel type/transmission (box plots), engine/mileage/rating vs price (scatter plots).
- **Multivariate:** correlation heatmap, engine-vs-price colored by fuel type, brand × fuel type price comparison.
- **Outlier Detection:** box plots per brand, fuel type, and EV vs ICE to flag unusually priced models.

## ❓ Business Questions Answered

1. Which car brand is the most expensive on average?
2. Does the type of fuel a car uses affect its price and mileage?
3. Are automatic cars costlier than manual cars, and are they more fuel efficient?
4. Which brand gives the best mileage?
5. Which brand offers the biggest engines?
6. Which brands are the most expensive in this market?
7. Which brands are the most affordable in this market?
8. Does paying more for a car mean it gets rated better by users?
9. How are premium cars different from budget cars?
10. Are electric cars more expensive than petrol/diesel cars, and do customers like them more?

## 💡 Key Insights

- Price correlates strongly with engine size (r = 0.79) and power (r = 0.90), but only weakly with mileage (r = -0.39).
- User rating is almost independent of price (r = 0.11) — budget cars are rated nearly as well as premium ones.
- EVs carry a ~72% price premium over ICE cars with no corresponding jump in user satisfaction.
- Box plots reveal brand-level outliers (e.g. a single premium model) can distort a brand's overall price image.

*(Full list of 8 insights and 5 recommendations available in the presentation.)*

## ▶️ How to Run

```bash
# 1. Install dependencies
pip install requests beautifulsoup4 pandas numpy matplotlib seaborn

# 2. Run the scraping notebook to collect fresh data
jupyter notebook new_car_scraping.ipynb

# 3. Run the cleaning + EDA notebook
jupyter notebook perform_eda.ipynb
```

## 📁 Deliverables

- [x] Jupyter Notebooks (scraping + EDA)
- [x] Scraped Dataset (`.csv`)
- [x] Cleaned Dataset (`.csv`)
- [x] Visualizations (box plots, heatmaps, distributions, comparisons)
- [x] Business Questions with Answers
- [x] Business Insights
- [x] Recommendations
- [x] Project Presentation (`.pptx`)

## 📬 Contact

**Abhijit Palai**
Feel free to connect on LinkedIn or open an issue for feedback/suggestions.

---
*This project was built as part of the Data Science program at Innomatics Research Labs.*

