# Market Basket Recommender: Which Product Should We Recommend?

Next-product recommendation for a grocery store from 38,765 purchases by 3,898 members (2014-2015, 167 products). Same-day purchases form a basket. Methods learn from purchases before July 2015 and are tested on the baskets of the last six months.

Data: Groceries Dataset (Kaggle).
Reference: the "Market Basket Analysis" notebook in Aman Kharwal's data repository. It uses apriori association rules with min support 0.0003, min confidence 0.05, min lift 3 and two-item rules.

## Evaluation

In each test basket with at least two products, every product is hidden in turn and five products are recommended from the rest. A hit means the hidden product is among the five (hit@5). There are 9,929 test cases; random recommendation would score about 3%.

## Results

| Method | Hit rate (hit@5) | Cases with a recommendation |
|---|---|---|
| Popularity ranking (course method) | 24.6% | 100% |
| Item-item correlation, products bought > 100 times (course method) | 14.3% | 100% |
| Reference: apriori rules | 0.1% | 6.5% |

## Key findings

- Two thirds of the baskets hold only two products, and product-to-product correlations are very weak (yogurt–whole milk: 0.09).
- The reference finds only 17 rules, each resting on 4–7 of 11,484 training baskets. In 9 of the 17 rules, the two products are never bought together in the test period: the rules memorise chance baskets.
- Popularity ranking works best here; correlation is second and far better than the reference.

## Files

| File | Content |
|---|---|
| `Grocery_Recommendation.ipynb` | Notebook |
| `Groceries_dataset.csv` | Data |
| `grocery_recommender.pkl` | Popularity list and item-item correlation matrix |

## Tools

Python, pandas, NumPy, Matplotlib, seaborn, mlxtend, joblib
