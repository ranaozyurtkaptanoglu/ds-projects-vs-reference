# Data Science Projects vs Reference Solutions

29 data science projects chosen from two public project lists ("85 Data Science Projects" and "230 Machine Learning Projects with Python"). Each project solves the problem with its own code and compares the result with the reference solution on the same data, using a validation set for every choice and a separate test set for the final number.

Each folder has an English and a Turkish notebook, a README with the results, and the saved model where there is one.

| # | Project | Topic |
|---|---|---|
| 01 | [Real Estate Price Prediction](01_Real_Estate_Price/) | Regression |
| 02 | [Dynamic Pricing Strategy](02_Dynamic_Pricing/) | Regression |
| 03 | [Price Elasticity of Demand](03_Price_Elasticity/) | Regression |
| 04 | [Customer Churn Prediction](04_Customer_Churn/) | Classification |
| 05 | [Classification on Highly Imbalanced Data: Insurance Claims](05_Imbalanced_Claims/) | Classification |
| 06 | [Water Quality: Is This Water Safe to Drink?](06_Water_Quality/) | Classification |
| 07 | [Delivery Zones: Geospatial Clustering](07_Geospatial_Clustering/) | Clustering |
| 08 | [Customer Personality Analysis: Customer Segmentation](08_Customer_Personality/) | Clustering |
| 09 | [Flower Recognition: CNN and Transfer Learning](09_Flower_Recognition/) | Computer Vision |
| 10 | [Amazon Alexa Reviews: Finding Unhappy Customers](10_Alexa_Reviews/) | NLP |
| 11 | [Flipkart Reviews: What Do Customers Really Think?](11_Flipkart_Reviews/) | NLP |
| 12 | [Hate Speech Detection: Telling Offensive Language Apart from Hate](12_Hate_Speech/) | NLP |
| 13 | [Market Basket Recommender: Which Product Should We Recommend?](13_Grocery_Recommendation/) | Recommender Systems |
| 14 | [Airline Passenger Forecast: How Many Passengers Will Fly in the Next Two Years?](14_Airline_Passengers/) | Time Series |
| 15 | [Which Streaming Service Is Better? A Visual Analysis of Netflix, Hulu, Prime Video and Disney+ Movie Catalogues](15_Streaming_Services/) | Data Visualization |
| 16 | [An AI Agent That Masters a Game: Keeping the Pole Balanced in CartPole](16_CartPole_Agent/) | AI Agents |
| 17 | [Stock Price Forecasting with LSTM: Tomorrow's Opening Price of Google Stock](17_Stock_LSTM/) | Deep Learning |
| 18 | [Classification with Neural Networks: Fashion-MNIST Clothing Images](18_Fashion_NN/) | Deep Learning |
| 19 | [Next Word Prediction: Sherlock Holmes Stories](19_Next_Word_Prediction/) | Deep Learning |
| 20 | [Credit Card Customer Clustering](20_Credit_Card_Clustering/) | Clustering |
| 21 | [Movie Recommendation: Class Methods vs a Hybrid Recommender](21_Movie_Recommender/) | Recommender Systems |
| 22 | [Delhi Daily Temperature Forecasting](22_Delhi_Weather_Forecast/) | Time Series |
| 23 | [Adidas Quarterly Revenue Forecasting](23_Adidas_Sales_Forecast/) | Time Series |
| 24 | [Instagram Reach Analysis: Where and Why Are Posts Seen?](24_Instagram_Reach/) | Data Visualization |
| 25 | [Unemployment in India: The Effect of the COVID-19 Lockdown on the States](25_India_Unemployment/) | Data Visualization |
| 26 | [Article Recommendation: How Accurate Are Content-Based Recommendations](26_Article_Recommender/) | Recommender Systems |
| 27 | [Handwritten Digit Recognition: From Naive Bayes to CNN](27_Handwritten_Digits/) | Computer Vision |
| 28 | [Sign Language Digits: CNN Accuracy on People Never Seen Before](28_Sign_Language_Digits/) | Computer Vision |
| 29 | [AI Car Salesman: Single-Step RAG vs a Multi-Agent System](29_Car_Salesman_Agents/) | AI Agents |

## Notes

- Large model files are not in this repository: the flower recognition model (project 09), the two LSTM models of project 19 (`next_word_lstm.keras`, `next_word_reference.keras`) and the ImageNet VGG16 weights used in project 28 (`vgg16_weights_tf_dim_ordering_tf_kernels_notop.h5`, downloadable from the Keras applications release).
- Project 28: unzip `Dataset.zip` next to the notebook.
- Project 29 runs a local model with Ollama (qwen3:8b); no API key is needed.

Author: Rana Özyurt Kaptanoğlu
