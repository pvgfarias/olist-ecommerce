# Brazilian E-Commerce Company (Olist): Deliveries, Reviews and Customers

An analysis of Olist, a company that connects small and medium Brazilian stores to large online marketplaces. We try to understand the growth of the business and where deliveries fell short, then build a model that flags orders likely to get a bad review, group customers into segments, and label review comments with AI. Built with Python, Pandas, scikit-learn, Hugging Face transformers and Google Colab.

Resumo (PT-BR): análise de ~100 mil pedidos da Olist em Python (Pandas). Principais resultados: 6,8% das entregas atrasaram (21% em AL), pedidos atrasados têm nota média 2,3 vs 4,3 e só 2,1% dos clientes voltam a comprar. Na Parte 2, um modelo de machine learning (scikit-learn) identifica no momento da entrega os pedidos com risco de avaliação negativa: ligando para os 10% de maior risco, o atendimento alcança 39% das avaliações negativas, com cerca de 4 vezes mais acerto do que ligando ao acaso. Na Parte 3, os clientes foram agrupados com k-means (RFM) em três segmentos, cada um com uma ação sugerida. Na Parte 4, um modelo de IA classificou comentários de avaliações: cerca de 62% das avaliações negativas falam de entregas atrasadas ou não recebidas.

## Questions Answered

1. How did orders and revenue change month by month?
2. Where are deliveries late, and by how much?
3. Do late deliveries hurt review scores?
4. Do customers come back?
5. Can we predict which orders will get a bad review, before the customer writes it? (Part 2)
6. Which groups of customers are there, and what should marketing do with each? (Part 3)
7. What do customers complain about in their reviews? (Part 4)

## Key Findings

1. The data shows a steady revenue growth through 2017 with a peak in November 2017 around Black Friday. In 2018 orders flattened at ~6-7k per month. 
2. About 6.8% of all the orders were late, with AL (21%) and MA (17%) being the top 2 states with the highest percentage of late orders. We also noticed most of the late orders were in the northeast region. North states had fewer late orders, probably because of longer estimated delivery dates. However, a big market like RJ (12%) had way more orders (12,353) and that affects more customers than AL and MA, which had fewer orders.
3. The late deliveries had a review score of around 2.3, which was 2 points below the 4.3 review score for orders on time. The difference is statistically significant (t-test, p < 0.001), however it is only an association, not an A/B test since lateness wasn't randomly assigned.
4. Out of all the customers, only 3% came back to make a second order. Out of those 2801 second orders, 853 were actually made on the same day. It showed that the actual percentage of customers who came back was even lower, at 2.1%. When customers came back they took a median of 76 days to do so. This shows that the business relies mostly on new customers, which can be worrisome for revenue if finding new customers becomes expensive. 

## Charts

Revenue peaked in November 2017 around Black Friday.
![Revenue peaked in November 2017 around Black Friday](images/revenue_m.png)

AL and MA had the highest percentage of late orders, about 3× and 2.5× the national average.
![AL and MA had the highest percentage of late orders, about 3× and 2.5× the national average](images/late_orders.png)

Review scores dipped considerably when orders were late.
![Review scores dipped considerably when orders were late](images/review_scores_on_time_late.png)

## Part 2: Predicting Bad Reviews

Part 1 showed that late orders get much worse reviews. Part 2 builds a model that flags, at the moment of delivery, the orders most likely to get a 1 or 2 star review, so customer care can reach out before the customer writes it.

- **Data:** 95,830 delivered orders with a review, 12.8% of them bad reviews. Only features known at delivery were used (delay, delivery time, price, freight, items, sellers, category, state), to avoid data leakage.
- **Models:** a baseline, a logistic regression and a random forest, in a scikit-learn pipeline.
- **Result:** calling the 10% riskiest orders catches 39% of all bad reviews, and about half of the calls reach a customer who really was going to leave one, about 4 times better than calling at random.
- **Drivers:** delivery delay matters most, followed by the number of items. Customer state adds nothing.
- **Recommendation:** the logistic regression, which performs almost the same as the random forest and is simpler to explain.

**Full write-up:** [bad_review_model.md](bad_review_model.md) · **Notebook:** [olist_bad_review_model.ipynb](olist_bad_review_model.ipynb)

## Part 3: Customer Segments

Customers were grouped with k-means on RFM features (Recency, Frequency, Monetary), using `customer_unique_id` so repeat buyers are counted as one person.

- **Data:** 93,358 customers with delivered orders. 97% bought only once, so Frequency was left out of the clustering and used afterwards to describe each segment. Spend was log-transformed because a few customers spent over R$10,000 while the median is R$90.
- **Choosing k:** k = 3 had the best silhouette score and the clearest elbow. The scores were close for all k (0.33 to 0.36), so the segments are useful cuts of a continuous spread, not sharply separated groups.

| Segment | Customers | Last order | Median spend | Repeat buyers | Suggested action |
|---|---|---|---|---|---|
| Recent high spenders | 33,273 | ~5 months ago | R$168 | 6% | Priority delivery and customer care, early access to promotions |
| Lapsed customers | 27,992 | ~14 months ago | R$84 | 2% | Win-back discount, tested first on a small group against a control group |
| Recent low spenders | 32,093 | ~5 months ago | R$45 | 1% | Grow the basket: free shipping above a minimum, product suggestions |

**Notebook:** [olist_customer_segments.ipynb](olist_customer_segments.ipynb)

## Part 4: What Do Customers Complain About? (AI labels)

A free multilingual model from Hugging Face (zero-shot classification) labeled a random sample of 300 Portuguese review comments into 6 categories, and the labels were checked against 50 comments I labeled by hand.

- **AI accuracy:** 64% agreement with my labels, well above random (about 17%), but not reliable for single comments. It handled clear complaints well and struggled with short, vague comments.
- **Delivery dominates:** about 62% of bad reviews were labeled as late or missing deliveries, which matches delivery delay being the top driver in the Part 2 model.
- **Product problems score lowest:** wrong or missing products averaged 1.67 stars and bad quality 2.14.
- **Customers feel delays the dates don't show:** orders labeled "late" were really late 29.8% of the time, versus about 3% for praise comments, but most "late" complaints were on orders that arrived within Olist's estimate.

**Notebook:** [olist_review_labels.ipynb](olist_review_labels.ipynb)

## Data
- Source: Brazilian E-Commerce Public Dataset by Olist [(Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- Scope: We only considered orders that were delivered. The first months (2016) and the last month have incomplete data, so read them with caution. We noted a drop in 2018's last month since the orders were probably still being delivered.
- Data decisions:
  - 97% of orders (96,476) were delivered. The rest were shipped, canceled, unavailable or still processing, which is why 2,965 orders have no delivery date.
  - On time orders are the ones that were delivered on or before the estimated day.
  - Revenue is the product price, excluding freight.
  - Second orders made on the same day are not counted as returning customers.
  - Some orders also have more than one review (529 extra rows). Part 2 keeps the first review of each order.
  - Part 3 counts recency from the day after the last order in the data (2018-08-30), since the data ends in 2018.
  - Part 4 uses a fixed random sample (`random_state=1`), so the hand labels always match the same 300 comments.

## How To Run
1. Create a folder in your Google Drive called 'olist' containing the csv files downloaded from Kaggle.
2. Open any notebook in Colab (File → Open notebook → GitHub), allow Drive access, then Runtime → Run all:
   - olist_analysis.ipynb (Part 1)
   - olist_bad_review_model.ipynb (Part 2)
   - olist_customer_segments.ipynb (Part 3)
   - olist_review_labels.ipynb (Part 4). The first run downloads the model (about 1 GB), and the comparison step needs `hand_labels_done.csv` in the same Drive folder.

## Next Steps
- Compare the repeat rate of customers whose first order was late vs on time.
- Add seller history features to the bad review model (see the full write-up).
- Test the win-back offer for lapsed customers with an A/B test before rolling it out.
- Compare the AI labels with a larger language model, using the same 50 hand labels.
