# Market Basket Recommender: Which Product Should We Recommend?

Next-product recommendation for a grocery store from 38,765 purchases by 3,898 members (2014-2015, 167 products). Same-day purchases form a basket. Methods learn from purchases before July 2015, and we check whether their findings still hold in the last six months.

Data: Groceries Dataset (Kaggle).
Reference: the "Market Basket Analysis" notebook in Aman Kharwal's data repository. It uses apriori association rules with min support 0.0003, min confidence 0.05, min lift 3 and two-item rules.

## Evaluation

The same calculations are repeated on the test period (July–December 2015): does the popularity top 10 stay in the top 10, do the correlations stay positive, and do the apriori rules come out again?

## Results

| Method | Training period | Repeated in test period | Share |
|---|---|---|---|
| Popularity ranking, top 10 products (course method) | 10 | 7 | 70% |
| Reference: apriori rules | 17 | 2 | 12% |

## Key findings

- Two thirds of the baskets hold only two products, and product-to-product correlations are very weak (yogurt–whole milk: 0.09 in training, 0.04 in the test period).
- The reference finds only 17 rules, each resting on 4–7 of 11,484 training baskets. Only 2 of them come out again in the test period: the rules memorise chance baskets.
- The popularity ranking is the most stable signal on this data; the first three products keep the same order in both periods.

## Files

| File | Content |
|---|---|
| `Grocery_Recommendation.ipynb` | Notebook |
| `Groceries_dataset.csv` | Data |
| `grocery_recommender.pkl` | Popularity table (training period) |

## Tools

Python, pandas, NumPy, Matplotlib, seaborn, mlxtend, joblib
