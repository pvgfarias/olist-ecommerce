# Brazilian E-Commerce Company (Olist): Deliveries, Reviews and Repeat Customers

An analysis of Olist, a company that connects small and medium Brazilian stores to large online marketplaces. We try to understand the growth of the business and where deliveries fell short, and then build a model that flags orders likely to get a bad review. Built with Python, Pandas, scikit-learn and Google Colab.

Resumo (PT-BR): análise de ~100 mil pedidos da Olist em Python (Pandas). Principais resultados: 6,8% das entregas atrasaram (21% em AL), pedidos atrasados têm nota média 2,3 vs 4,3 e só 2,1% dos clientes voltam a comprar. Na Parte 2, um modelo de machine learning (scikit-learn) identifica no momento da entrega os pedidos com risco de avaliação negativa: ligando para os 10% de maior risco, o atendimento alcança 39% das avaliações negativas, com cerca de 4 vezes mais acerto do que ligando ao acaso.

## Questions Answered

1. How did orders and revenue change month by month?
2. Where are deliveries late, and by how much?
3. Do late deliveries hurt review scores?
4. Do customers come back?
5. Can we predict which orders will get a bad review, before the customer writes it? (Part 2)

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

## Data
- Source: Brazilian E-Commerce Public Dataset by Olist [(Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- Scope: We only considered orders that were delivered. The first months (2016) and the last month have incomplete data, so read them with caution. We noted a drop in 2018's last month since the orders were probably still being delivered.
- Data decisions:
  - 97% of orders (96,476) were delivered. The rest were shipped, canceled, unavailable or still processing, which is why 2,965 orders have no delivery date.
  - On time orders are the ones that were delivered on or before the estimated day.
  - Revenue is the product price, excluding freight.
  - Second orders made on the same day are not counted as returning customers.
  - Some orders also have more than one review (529 extra rows). Part 2 keeps the first review of each order.

## How To Run
1. Create a folder in your Google Drive called 'olist' containing the csv files downloaded from Kaggle.
2. Open olist_analysis.ipynb (Part 1) or olist_bad_review_model.ipynb (Part 2) in Colab (File → Open notebook → GitHub), allow Drive access, then Runtime → Run all.

## Next Steps
- Compare the repeat rate of customers whose first order was late vs on time.
- Add seller history features to the bad review model (see the full write-up).
