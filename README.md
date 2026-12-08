# Table Trail Bengaluru

**What should I try if I like Jalsa?** I built Bengaluru Bites to find similar restaurants in Bengaluru using Zomato reviews. The project also explores how restaurants are listed across the city and compares models for predicting their ratings.

![Bengaluru restaurant discovery. The dataset contains 51,717 listings and 12,494 distinct normalized name-and-address pairs. The left panel shows the six best-represented neighborhoods. The right panel shows five recommendations for Jalsa.](docs/images/bengaluru-restaurant-discovery.png)

The neighborhood chart counts distinct name-and-address pairs to reduce repeat listings. For the Jalsa query, I use review similarity to find candidates, then rank those candidates by scaled mean rating.

## Project workflow

- **Explore the listings.** I use pandas and Seaborn to look at neighborhood coverage, restaurant types, ordering and booking options, costs, and ratings.
- **Find similar restaurants.** I clean the review text, represent single words and two-word phrases with TF-IDF, and use cosine similarity to find restaurants with similar review vocabulary. The Jalsa example surfaces AB’s Absolute Barbecues, House of Commons, and Communiti.
- **Predict restaurant ratings.** I compare four regressors against a median-rating baseline using the same held-out outlets.

## Listing and review findings

Online ordering appeared in about **66%** of the cleaned listing rows. Table booking appeared in about **15%**. These charts count listing rows, so some outlets appear more than once.

| Online ordering | Table booking |
| --- | --- |
| ![About 27,000 listings offered online ordering and about 14,000 did not](docs/images/online-ordering.png) | ![About 6,300 listings offered table booking and about 35,000 did not](docs/images/table-booking.png) |

## How to run

1. Download the [Zomato Bangalore Restaurants dataset](https://www.kaggle.com/datasets/himanshupoddar/zomato-bangalore-restaurants) and place `zomato.csv` beside the notebook.
2. From the project folder, open the notebook in Jupyter.

```sh
jupyter notebook Zomato_Analysis_reccomendation.ipynb
```

Use the **Evaluation** section to reproduce the ratings table below. I ran it with pandas 2.2.3 and scikit-learn 1.5.2. The exploratory and recommendation sections use older NumPy and pandas APIs.

## Repository layout

| Path | Contents |
| --- | --- |
| [`Zomato_Analysis_reccomendation.ipynb`](Zomato_Analysis_reccomendation.ipynb) | Analysis, recommendations, and model evaluation |
| [`docs/findings.md`](docs/findings.md) | Key findings and how to interpret the results |
| `docs/images/` | Restaurant discovery visual and service charts |

## Evaluation

To see how well the rating models work on unseen outlets, I grouped listings by normalized restaurant name and address. Every model used the same split, with **1,901 outlets** in the test set and zero outlet overlap. I parsed prices such as `1,400` as `1400` and fit preprocessing on the training data.

**Extra Trees had the lowest mean absolute error at 0.229 rating points, about 37% below the training-median baseline.** Random forest was close behind.

| Model | MAE ↓ | RMSE ↓ | R² ↑ |
| --- | ---: | ---: | ---: |
| Extra Trees | **0.2286** | **0.3165** | **0.5140** |
| Random forest | 0.2304 | 0.3189 | 0.5066 |
| Decision tree | 0.2610 | 0.3623 | 0.3631 |
| Linear regression | 0.2781 | 0.3565 | 0.3834 |
| Training median | 0.3629 | 0.4571 | −0.0140 |

MAE and RMSE are measured in rating points on the 1–5 scale. The results reflect one split of the Bengaluru dataset and assume vote counts are available when making a prediction.
