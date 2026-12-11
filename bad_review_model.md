## Part 2: Predicting bad reviews

**Notebook:** [olist_bad_review_model.ipynb](olist_bad_review_model.ipynb)

### Question
Part 1 showed that late orders get much worse reviews. Part 2 asks the next question: **can we flag the orders likely to get a bad review (1 or 2 stars) at the moment they're delivered, so customer care can reach out before the customer writes the review?**

### Data
- One row per delivered order with a review: **95,830 orders**.
- Target: `bad_review` = 1 if the score is 1 or 2. **12.8%** of orders are bad reviews, so the classes are imbalanced.
- Features known at delivery time: delivery delay, days to deliver, total price, total freight, number of items, number of sellers, product category (top 15, the rest grouped as "other") and customer state.
- Left out on purpose to avoid data leakage: anything from the review itself (score, text, review dates).

### Approach
1. Stratified train/test split (80/20), so both sets keep the 12.8% bad review rate.
2. A scikit-learn pipeline: median imputation and scaling for numbers, most-frequent imputation and one-hot encoding for categories, all fit on the training set only.
3. Three models: a baseline that always predicts "good review", a logistic regression and a random forest (`class_weight='balanced'`).
4. Instead of the default 0.5 threshold, the models are compared on a fixed **call capacity**: the share of orders customer care can contact.

### Results

**At the default 0.5 threshold (test set, 19,166 orders):**

| Model | Accuracy | Recall | Precision | ROC AUC |
|---|---|---|---|---|
| Baseline (always "good") | 0.872 | 0.000 | – | 0.500 |
| Logistic regression | 0.884 | 0.166 | 0.707 | 0.735 |
| Random forest | 0.891 | 0.280 | 0.676 | 0.731 |

The baseline gets 87% accuracy while catching no bad reviews at all, which is why accuracy isn't the metric to watch here.

**Calling the riskiest orders first:**

| Orders called | Model | Recall | Precision |
|---|---|---|---|
| 5% | Logistic regression | 0.255 | 0.652 |
| 5% | Random forest | 0.269 | 0.688 |
| 10% | Logistic regression | 0.390 | 0.499 |
| 10% | Random forest | 0.397 | 0.509 |
| 20% | Logistic regression | 0.518 | 0.331 |
| 20% | Random forest | 0.523 | 0.334 |

- Calling the top **10%** catches about **39%** of all bad reviews, and about **half** of the calls reach a customer who really was going to leave one. Calling at random would hit only 12.8%, so each call is about **4 times** more useful.
- Going from 10% to 20% of orders adds 1,916 calls, but only about 16% of them hit, barely above random. 10% looks like a sensible capacity.

### What drives bad reviews
Measured with permutation importance (how much ROC AUC drops when a feature is shuffled):
1. **Delivery delay**, by far the strongest signal, which matches Part 1.
2. **Number of items** in the order, a less obvious second.
3. Price, freight, category and number of sellers add little, and customer state adds nothing.

### Recommendation
Use the **logistic regression**. Both models perform almost the same once they get the same number of calls, and the logistic regression is simpler, faster and easier to explain. In practice, each order would get a risk score when it's delivered, and customer care would contact the riskiest 10%.

### Limitations and next steps
- The 10% call capacity is an assumption, not a real Olist number.
- The model doesn't know the customer's history, the seller's past ratings or product details, and an ROC AUC of about 0.73 is decent but not strong. It shows patterns, not causes.
- Next: add seller history features, choose the capacity on a validation set instead of the test set, and tune the random forest.

### Tools
Python, pandas, scikit-learn (Pipeline, ColumnTransformer, LogisticRegression, RandomForestClassifier, permutation importance).
