# Bengaluru Bites Findings

I used Zomato listings to explore restaurant coverage across Bengaluru and predict restaurant ratings. I also wanted to answer a practical question. **If I like Jalsa, what else might I enjoy?** I used review text to find restaurants with similar descriptions from diners.

## How I prepared the data

I started with **51,717 listing rows and 17 columns**. I dropped URLs, phone numbers, and the dish-liked field, then removed exact duplicates and rows with missing values. That left **43,499 rows**. I converted ratings such as `4.1/5` to numbers and filtered out `NEW` and `-`, leaving **41,237 rated rows** for the cleaned-data charts. I also standardized restaurant names and converted the ordering and booking flags to Boolean values.

I found **12,494 distinct normalized name-and-address pairs** in the raw data. I treat those pairs as an approximation of individual outlets. The same outlet can appear on several listing rows, which matters when counting restaurants or splitting the data for modeling.

## What I found in the listings

| What I looked at | What I found |
| --- | --- |
| **Online ordering and table booking** | Of the 41,237 rated listings, **27,081 (66%)** offered online ordering and **6,299 (15%)** offered table booking. Booking appeared on about **40%** of listings rated 4.0–4.9 and about **5%** of listings below 4.0. This is an association in the dataset. [Online ordering](images/online-ordering.png) · [Table booking](images/table-booking.png) · [Booking by rating](images/exploration/table-booking-by-rating.png) |
| **Neighborhood and listing area** | BTM had the most raw listing rows by outlet location (**5,124**) and also led the cleaned counts by listing area (**2,580**). When I counted distinct name-and-address pairs by outlet neighborhood, Whitefield came first (**887**), followed by Electronic City (**730**) and BTM (**728**). The location and listing-area fields answer different questions about coverage. [Raw outlet locations](images/exploration/raw-outlet-locations.png) · [Cleaned listing areas](images/exploration/listing-areas.png) · [Listing area by rating](images/exploration/listing-area-and-rating.png) · [Outlet coverage](images/bengaluru-restaurant-discovery.png) |
| **Restaurant format and service category** | Quick Bites and Casual Dining were the most common restaurant formats before and after cleaning, with **13,871** and **9,608** cleaned rows. Delivery (**20,431**) and Dine-out (**14,062**) led the separate service-category field and made up most rows in the ratings chart. [Raw formats](images/exploration/raw-restaurant-formats.png) · [Cleaned formats](images/exploration/cleaned-restaurant-formats.png) · [Format by rating](images/exploration/restaurant-format-and-rating.png) · [Service categories](images/exploration/service-categories.png) · [Service category by rating](images/exploration/service-category-and-rating.png) |
| **Ratings and cost** | Ratings ranged from **1.8 to 4.9**, with **3.9** the most common rating. About **63%** of rated listings fell between 3.5 and 4.2. The cost chart reflects an issue in the initial parser, which treated `1,400` as `1.4`. I corrected the price conversion for the outlet-level evaluation. [Original cost chart](images/exploration/original-cost-distribution.png) |
| **Frequently listed names** | Cafe Coffee Day (**96** rows), Onesta (**85**), and Just Bake (**73**) led the name counts. The plot measures how often each name appears in the dataset. [Top 25 names](images/exploration/most-listed-names.png) |

I also used a Kendall correlation heatmap to explore relationships between fields. Rating and vote count had a positive association of about **0.53**. For nominal categories such as name, location, and cuisine, I had assigned integer codes, so their apparent correlations can depend on how those codes were assigned. [Correlation heatmap](images/exploration/correlation.png)

## My first rating-model comparison

I trained four regression models using structured listing features such as vote count, location, cuisine, cost, and booking availability. The original row-level experiments produced these scores.

| Model | Original R² |
| --- | ---: |
| Linear regression | 0.274 |
| Decision tree | 0.853 |
| Random forest | 0.877 |
| Extra Trees | 0.941 |

Extra Trees had the highest saved score, but linear regression used a different split seed from the tree experiments. When I recreated the Extra Trees split, about **95%** of its test rows shared a name-and-address pair with training. I used that finding to design the outlet-grouped evaluation below.

## What the review recommender returned for Jalsa

I lowercased the review text, removed punctuation and stopwords, and used a URL filter. I represented single words and two-word phrases with **TF-IDF** on a 50% sample of the cleaned listings. For each query, I ranked candidates by **cosine similarity**, then sorted the shortlist by scaled mean rating. I averaged ratings by restaurant name and rescaled those means to 1–5 for the final sort.

The Jalsa run returned these eight restaurants. The values below are the rescaled means used for ranking.

| Rank | Restaurant | Scaled mean rating |
| ---: | --- | ---: |
| 1 | AB’s Absolute Barbecues | 4.86 |
| 2 | House of Commons | 4.77 |
| 3 | Communiti | 4.67 |
| 4 | The Globe Grub | 4.48 |
| 5 | The Pallet | 4.48 |
| 6 | Deja Vu Resto Bar | 4.35 |
| 7 | Cinnamon | 3.62 |
| 8 | West Wood | 3.45 |

The review match finds the candidates and the rating determines their final order. The original workflow samples rows and uses the first matching row for the query name, so another run can return a different shortlist. [Jalsa example](images/bengaluru-restaurant-discovery.png)

## Evaluation on unseen outlets

I grouped listings by name and address so each outlet stayed on one side of the split. The test set contained **3,422 rows from 1,901 outlets**, with zero outlet overlap. I parsed costs as full amounts, fit preprocessing on the training data, and scored all models on the same test set against a training-median baseline.

Extra Trees had the lowest mean absolute error at **0.2286 rating points**. Random forest was close at **0.2304**, and the baseline scored **0.3629**. That’s about a **37% reduction in average error** for Extra Trees on this split. The result describes prediction for held-out outlets in this dataset when predictors such as vote counts are available. [Full evaluation results](../README.md#evaluation)
