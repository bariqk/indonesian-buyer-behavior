# Indonesian E-Commerce Buyer Behavior

### A Deep Dive into 40,000 Tokopedia Product Reviews

![Python](https://img.shields.io/badge/Python-3.10-blue?style=flat-square&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.0-lightblue?style=flat-square)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)
![Reviews](https://img.shields.io/badge/Reviews-40%2C540-orange?style=flat-square)

---

## Overview

What do 40,000 Tokopedia reviews actually reveal about Indonesian online shoppers?

This project performs end-to-end exploratory data analysis on real product review data from Tokopedia, one of Indonesia's two dominant e-commerce platforms. The analysis covers 3,652 unique products across 5 categories, sold by 158 sellers, with a total of 40,540 cleaned reviews after preprocessing.

The goal is not just to summarize the data but to extract behavior patterns that matter: which categories consistently satisfy buyers, whether sales volume predicts quality, what language unhappy buyers use, and how the seller landscape is structured.

---

## The 5 Key Findings

### 1. Tokopedia buyers are overwhelmingly positive, but the signal is skewed

93.2% of all reviews are 4 or 5 stars. The platform-wide average rating is 4.64 out of 5. While this looks like strong satisfaction across the board, the distribution is heavily right-skewed and masks meaningful variation at the category level. Only 2.3% of reviews are negative (1-2 stars), which makes those reviews statistically rare but analytically rich.

![Rating Distribution](visuals/overall_rating_distribution.png)

---

### 2. A clear satisfaction gap exists between categories

Electronics leads with a 96.3% satisfaction rate and an average rating of 4.76. Mobile Phones trails at 85.1%, the only category that falls below 90%. The 11.2-point gap between the best and worst-performing categories suggests that buyer expectations, product complexity, and delivery fragility vary significantly by category type.

| Category         | Avg Rating | Satisfaction (4-5★) |
| ---------------- | ---------- | ------------------- |
| Electronics      | 4.76       | 96.3%               |
| Tools & Hardware | 4.64       | 94.5%               |
| Fashion          | 4.67       | 93.6%               |
| Sports           | 4.58       | 92.7%               |
| Mobile Phones    | 4.38       | 85.1%               |

![Satisfaction Score](visuals/satisfaction_score_per_category.png)

---

### 3. Sales volume and product quality are essentially unrelated

The correlation between units sold and product rating across all 3,652 products is 0.011, which is statistically negligible. This means that a product selling thousands of units is no more likely to have a high rating than one selling a handful. Popularity on Tokopedia is driven by price positioning, promotions, and platform visibility, not quality alone.

![Sold vs Rating](visuals/summary_finding3.png)

---

### 4. The seller landscape is highly fragmented, with a classic long-tail structure

Of 158 sellers in the dataset, 87 (55%) list only a single product. The 19 power sellers with 50 or more products in their catalog account for a disproportionate share of total sales volume. This is a textbook long-tail market: a small number of high-volume sellers dominate transactions while the majority of sellers operate at minimal scale.

![Seller Size](visuals/seller_portfolio_size.png)

---

### 5. Unhappy buyers write nearly twice as much, and their complaints are consistent

1-star reviews average 102 characters. 5-star reviews average 53 characters. Positive reviews cluster around three themes: product accuracy (barang sesuai), delivery speed (cepat, pengiriman), and seller responsiveness (respon). Negative reviews converge on: disappointment (kecewa), damaged goods (rusak), and slow shipping (lama). These patterns hold consistently across all five categories.

![Review Length vs Rating](visuals/review_length_vs_rating.png)
![Word Comparison](visuals/top_words_by_rating.png)

---

## Dataset

| Field           | Detail                                                                                                   |
| --------------- | -------------------------------------------------------------------------------------------------------- |
| Source          | [Kaggle: Tokopedia Product Reviews](https://www.kaggle.com/datasets/farhan999/tokopedia-product-reviews) |
| Raw rows        | 40,607                                                                                                   |
| Cleaned rows    | 40,540                                                                                                   |
| Unique products | 3,652                                                                                                    |
| Unique sellers  | 158                                                                                                      |
| Categories      | Electronics, Fashion, Sports, Mobile Phones, Tools & Hardware                                            |
| Key columns     | `text`, `rating`, `category`, `product_name`, `sold`, `shop_id`                                          |

The `sold` column required custom parsing to handle Indonesian shorthand notation (`1rb` = 1,000 units, `2.5rb` = 2,500 units) before any numerical analysis could be performed.

---

## Project Structure

```
tokopedia-eda/
├── data/
│   ├── raw/                        original dataset from Kaggle
│   └── processed/                  cleaned dataset output
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_eda_overview.ipynb
│   ├── 03_category_analysis.ipynb
│   ├── 04_seller_behavior.ipynb
│   ├── 05_review_text_analysis.ipynb
│   └── 06_insights_summary.ipynb
├── visuals/                        all exported charts (PNG)
├── requirements.txt
└── README.md
```

---

## Tech Stack

| Library              | Purpose                                    |
| -------------------- | ------------------------------------------ |
| `pandas`             | Data loading, cleaning, aggregation        |
| `numpy`              | Numerical operations and outlier detection |
| `matplotlib`         | Core chart generation                      |
| `seaborn`            | Statistical visualizations                 |
| `wordcloud`          | Review text visualization                  |
| `re` / `collections` | Text preprocessing and word frequency      |

---

## Future Work

- Train a sentiment classifier using IndoBERT or a fine-tuned multilingual transformer on the full review corpus
- Add time series analysis on review timestamps to track how satisfaction shifts over time
- Integrate product pricing data to explore the relationship between price tier and satisfaction by category
- Build a live scraping pipeline to continuously refresh the dataset with new reviews
- Extend the analysis to Shopee once a comparable dataset is available for cross-platform behavioral comparison

---
