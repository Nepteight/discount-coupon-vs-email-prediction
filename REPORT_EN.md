<div align="center">

# 🛒 Predicting Whether Customers Should Receive a Discount Coupon or a Regular Email

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![matplotlib](https://img.shields.io/badge/matplotlib-11557C)
![Kaggle](https://img.shields.io/badge/Dataset-Kaggle-20BEFF?logo=kaggle&logoColor=white)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/14xtSfhxTrsqKtGmm19oAg-E6FUXa0l6J?usp=sharing)

</div>

> 🎯 A Machine Learning project that tackles discount optimization for shoppers who abandon their carts in e-commerce.

---

## 📑 Table of Contents

| # | Section |
|:-:|---|
| 1 | [📌 Project Introduction](#project-introduction) |
| 2 | [🗂️ Dataset Introduction](#dataset-introduction) |
| 3 | [❓ Problem Statement](#problem-statement) |
| 4 | [🧭 Approach](#approach) |
| 5 | [🧪 Implementation](#implementation) |
| 6 | [🏁 Conclusion](#conclusion) |

---

<a id="project-introduction"></a>

## 📌 1. Project Introduction

| | |
|---|---|
| 🏷️ **Project name** | Predicting Whether Customers Should Receive a Discount Coupon or a Regular Email |
| 🎯 **Objective** | Build a binary classification model that decides, for each customer with items in their cart, whether to send a **discount coupon** or a **value email** (no discount). |
| 🏢 **Domain** | E-commerce, cosmetics/skincare industry. |
| 🛠️ **Tools** | Python, Google Colab, pandas, scikit-learn, matplotlib. |
| 👤 **Author** | Phạm Đức Vinh |

---

<a id="dataset-introduction"></a>

## 🗂️ 2. Dataset Introduction

| | |
|---|---|
| 🌐 **Source** | Kaggle |
| 🔗 **Link** | https://www.kaggle.com/datasets/prabhanshukamal2121/e-commerce |
| 📄 **File** | `customer_segmentation_discount.csv` |
| 📏 **Size** | 1,000 rows, 24 columns. Each row is one shopping session of one customer. |
| ✅ **Quality** | No missing cells, `user_id` has no duplicates. |
| 🎯 **Target variable** | `should_receive_discount` (0 = value email, 1 = discount coupon). |

### 📖 Data Dictionary

| Group | Columns | Meaning |
|---|---|---|
| 👤 **Demographics** | `age`, `gender`, `annual_income` | Age, gender (0: male, 1: female), annual income (USD) |
| 🧭 **Session context** | `device_mobile`, `traffic_source`, `product_category` | Device, traffic source (1: Paid Ad, 2: Email, 3: TikTok, 4: Search), product category (0: Serum, 1: SPF, 2: Night Lipids, 3: Cleanser) |
| 🛒 **In-session behavior** | `current_session_duration_sec`, `time_spent_deviation`, `pages_viewed`, `basket_icon_click`, `cart_items_count_this_session`, `cart_total_value`, `scrolled_to_reviews`, `checked_delivery_pdp`, `saw_checkout` | Session length, deviation from usual habit, pages viewed, cart interactions, viewed reviews, checked delivery info, reached checkout |
| 🧾 **Customer history** | `sign_in`, `is_returning_user`, `lifetime_purchases_count`, `customer_conversion_rate`, `days_since_last_discount`, `previous_review_sentiment`, `social_channels_followed_count` | Logged in, returning customer, number of past orders, conversion rate, days since the last discount (999 = never), previous review sentiment (0: negative, 1: none, 2: positive), number of social channels followed |
| 🏷️ **Label** | `should_receive_discount` | 0: value email, 1: discount coupon |

---

<a id="problem-statement"></a>

## ❓ 3. Problem Statement

When a customer leaves items in their cart without paying, the store wants to send an email to bring them back. There are two options:

| 🎟️ Email with a discount coupon | ✉️ Value email |
|---|---|
| Easier to convince the customer to buy, but reduces profit. | Costs nothing, but may not be persuasive enough. |

If everyone gets a discount, money is wasted, because many customers had already decided to buy. If nobody gets a discount, the store loses customers who need an extra push. These two types of customers look the same on the surface, so behavior and history are needed to tell them apart.

> **❓ Question to answer:** For each customer, should we send a discount coupon or a value email?

---

<a id="approach"></a>

## 🧭 4. Approach

This is a **binary classification** problem (supervised learning). The steps are:

1. 🔎 Read and explore the data.
2. 🧐 Check data quality (empty-cart sessions, contradictions between columns).
3. 🧹 Process features: split a "never discounted" flag out of the 999 code, encode categorical variables, drop sensitive columns (age, gender, income) and `user_id`.
4. ✂️ Split the data into train/test (80/20, keeping the label proportion).
5. 🤖 Compare 3 models: Logistic Regression (baseline), Random Forest, Gradient Boosting, using 5-fold cross-validation.
6. 📏 Evaluate on the test set with Accuracy, Precision, Recall, F1, ROC-AUC and the confusion matrix. Compare with the "always predict coupon" baseline.
7. 🎚️ Choose the decision threshold based on the cost of wrongly sent coupons and missed customers.
8. 💬 Explain the model with feature importance.

> **Note:** The label is an existing marketing decision, not a purchase outcome. The model learns to imitate that decision and cannot yet measure the real effectiveness of discount coupons.

---

<a id="implementation"></a>

## 🧪 5. Implementation

> ▶️ **Run this project yourself:** click the button below to open the notebook in Google Colab, upload the file `customer_segmentation_discount.csv` (Kaggle link in Section 2) when prompted, then run the cells one by one from top to bottom.
>
> [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/14xtSfhxTrsqKtGmm19oAg-E6FUXa0l6J?usp=sharing)

### 🔹 Step 1: Import libraries

Import the libraries for data processing, plotting and machine learning.

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

from sklearn.model_selection import train_test_split, StratifiedKFold, cross_val_score
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.ensemble import RandomForestClassifier, GradientBoostingClassifier
from sklearn.inspection import permutation_importance
from sklearn.metrics import (accuracy_score, precision_score, recall_score, f1_score,
                             roc_auc_score, ConfusionMatrixDisplay)

from google.colab import files
```

---

### 🔹 Step 2: Upload the file and read the data

Upload the csv file to Colab and read it into a data table.

```python
uploaded = files.upload()
df = pd.read_csv('customer_segmentation_discount.csv')
print('Kích thước (dòng, cột):', df.shape)
display(df.head())
```

**📤 Output:**

![CELL 2](/assets/cell2_1.png)

![CELL 2](/assets/cell2_2.png)

![CELL 2](/assets/cell2_3.png)

---

### 🔹 Step 3: Data overview

Check for missing cells, duplicate rows, label proportions and basic statistics.

```python
print('Tổng ô bị thiếu:', df.isna().sum().sum())
print('Số user_id bị trùng:', df['user_id'].duplicated().sum())
print('\nTỷ lệ nhãn (1 = tặng mã, 0 = email thường):')
print(df['should_receive_discount'].value_counts(normalize=True).round(3))
display(df.describe().T)
```

**📤 Output:**

![CELL 3](/assets/cell3.png)

**📝 Comments:**

> **📊 Reading the key numbers:** 1,000 rows x 24 columns, no missing cells, no duplicate `user_id`. The label splits into 74.3% discount coupon (743 rows) and 25.7% value email (257 rows). The average cart is 44.65 USD (median 34.84 USD), 80.6% of sessions have a basket click, 45.6% reach checkout, and 52.4% are returning customers.

> **⚖️ Comparison and cross-checking:** Every column falls within the range stated in the data dictionary: age 18-64 (vs. 18-65), income 18,000-112,476 USD (cap 150,000), cart value 2.99-216.70 USD (cap 250), pages viewed 1-13 (cap 15), number of orders 0-9 (cap 12). The average cart value is higher than the median, meaning a small number of very large carts skew it upward.

> **🔍 Finding causes / errors:** There are no format errors or out-of-range values. Two details deserve attention: `days_since_last_discount` has its 75th percentile and its maximum both equal to 999, which per the dictionary is the code for "never discounted", so the average of 529 days is meaningless. `customer_conversion_rate` has a minimum of 0.005 equal to the 25th percentile, while the formula `purchases / total_page_views` would give 0 for customers who never purchased, which suggests this value was smoothed to 0.005.

> **💡 Practical meaning:** Because the label is imbalanced, a model that always predicts "coupon" is already right about 74% of the time, so accuracy must be compared with this baseline. The data needs no missing-value handling, but the 999 code must be split out as its own flag.

---

### 🔹 Step 4: Data quality check

Check empty-cart sessions, contradictions between columns and the number of customers never given a discount.

```python
same = (df['device_mobile'] == df['sign_in']).mean() * 100
print(f'device_mobile giống sign_in ở {same:.1f}% số dòng')

empty_cart = df['cart_items_count_this_session'] == 0
print('Số phiên giỏ trống (0 món):', empty_cart.sum())
print('Giỏ trống nhưng cart_total_value > 0:', (empty_cart & (df['cart_total_value'] > 0)).sum())
print('Không click giỏ nhưng có món trong giỏ:',
      ((df['basket_icon_click'] == 0) & (df['cart_items_count_this_session'] > 0)).sum())
print('Có click giỏ nhưng giỏ trống:',
      ((df['basket_icon_click'] == 1) & empty_cart).sum())
print('Số khách chưa từng được giảm giá (999):', (df['days_since_last_discount'] == 999).sum())

print('\nTỷ lệ được tặng mã, chia theo giỏ trống / có hàng:')
display(df.groupby(empty_cart)['should_receive_discount'].agg(['count', 'mean']).round(3))
```

**📤 Output:**

![CELL 4](/assets/cell4.png)

**📝 Comments:**

> **📊 Reading the key numbers:** `device_mobile` matches `sign_in` in 54.2% of rows. There are 246 empty-cart sessions (24.6%), and all 246 have `cart_total_value` greater than 0. There are 52 sessions with a basket click but an empty cart, and 0 sessions with items but no basket click. 495 customers (49.5%) carry the code 999. The coupon rate is 61.8% for the empty-cart group (246 sessions) and 78.4% for the group with items (754 sessions).

> **⚖️ Comparison and cross-checking:** The two columns `device_mobile` and `sign_in` share the same proportions, 64.2% / 35.8%. If the two columns were fully independent, the expected match rate would be 0.642² + 0.358² ≈ 54.0%, which is close to the observed 54.2%, so the two columns are not duplicates. The empty-cart group receives coupons 16.6 percentage points less often than the group with items.

> **🔍 Finding causes / errors:** According to the dictionary, `cart_total_value` is the value of the cart as it currently stands, and its minimum is 2.99 USD, meaning no session has a value of 0. Yet 24.6% of sessions have 0 items. This is a logical contradiction, because a cart with no items should have a value of 0. The cart value may have been recorded independently of the item count, or recorded before the customer removed the items. For the 52 sessions with a basket click but an empty cart, there is not yet enough basis to call it an error, since the customer may have removed all items.

> **💡 Practical meaning:** These 246 sessions are not truly "abandoned carts" as defined by the problem. Because cart value and item count are two strong signals for the label, this inconsistency could affect the model. It is worth asking the data source and re-running the model with these 246 sessions removed for comparison. The main version keeps them.

---

### 🔹 Step 5: Prepare features

Split out a "never discounted" flag, encode categorical variables, drop unused columns.

```python
data = df.copy()

data['never_discounted'] = (data['days_since_last_discount'] == 999).astype(int)
real_median = data.loc[data['days_since_last_discount'] != 999, 'days_since_last_discount'].median()
data['days_since_last_discount'] = data['days_since_last_discount'].replace(999, real_median)

cat_cols = ['traffic_source', 'product_category', 'previous_review_sentiment']
data = pd.get_dummies(data, columns=cat_cols, dtype=int)

data = data.drop(columns=['user_id', 'age', 'gender', 'annual_income'])

X = data.drop(columns=['should_receive_discount'])
y = data['should_receive_discount']
print('Số đặc trưng dùng để học:', X.shape[1])
print(list(X.columns))
```

**📤 Output:**

```text
Số đặc trưng dùng để học: 28
['device_mobile', 'current_session_duration_sec', 'time_spent_deviation', 'pages_viewed', 'basket_icon_click', 'cart_items_count_this_session', 'cart_total_value', 'scrolled_to_reviews', 'checked_delivery_pdp', 'saw_checkout', 'sign_in', 'is_returning_user', 'lifetime_purchases_count', 'customer_conversion_rate', 'days_since_last_discount', 'social_channels_followed_count', 'never_discounted', 'traffic_source_1', 'traffic_source_2', 'traffic_source_3', 'traffic_source_4', 'product_category_0', 'product_category_1', 'product_category_2', 'product_category_3', 'previous_review_sentiment_0', 'previous_review_sentiment_1', 'previous_review_sentiment_2']
```

---

### 🔹 Step 6: Train/test split

Use 80% for learning and 20% for testing, keeping the label proportion.

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y)

print('Train:', X_train.shape, '| Test:', X_test.shape)
print('Tỷ lệ nhãn 1 ở train:', round(y_train.mean(), 3), '| ở test:', round(y_test.mean(), 3))
```

**📤 Output:**

![CELL 6](/assets/cell6.png)

---

### 🔹 Step 7: Compare 3 models with cross-validation

```python
models = {
    'Logistic Regression': Pipeline([
        ('scale', StandardScaler()),
        ('model', LogisticRegression(max_iter=1000))]),
    'Random Forest': RandomForestClassifier(n_estimators=300, random_state=42),
    'Gradient Boosting': GradientBoostingClassifier(random_state=42),
}

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
for name, m in models.items():
    scores = cross_val_score(m, X_train, y_train, cv=cv, scoring='roc_auc')
    print(f'{name:22s} ROC-AUC trung bình: {scores.mean():.3f} (±{scores.std():.3f})')
```

**📤 Output:**

![CELL 7](/assets/cell7.png)

**📝 Comments:**

> **📊 Reading the key numbers:** Average ROC-AUC (5-fold cross-validation on 800 training rows): Logistic Regression 0.764 (±0.016), Random Forest 0.758 (±0.018), Gradient Boosting 0.758 (±0.020).

> **⚖️ Comparison and cross-checking:** The largest gap among the three models is only 0.006, smaller than the standard deviation (0.016-0.020), so we cannot say which model is better. All three are about 0.26 above random guessing (0.5).

> **🔍 Finding causes / errors:** No errors. A plausible reason is that the training set is small (800 rows), so complex models struggle to extract more, and the strong signals such as cart value and days since the last discount have fairly simple effects, so a linear model already captures them.

> **💡 Practical meaning:** An ROC-AUC of 0.76 means that when you pick one customer who should get a coupon and one who should get an email at random, the model ranks them in the correct order about 76% of the time. This is decent but not enough to fully trust automated decisions. Since the simple model is on par, Logistic Regression is preferred for being easy to explain and lightweight.

---

### 🔹 Step 8: Train and evaluate on the test set

```python
results = []
fitted = {}
for name, m in models.items():
    m.fit(X_train, y_train)
    fitted[name] = m
    pred = m.predict(X_test)
    proba = m.predict_proba(X_test)[:, 1]
    results.append({
        'Mô hình': name,
        'Accuracy': accuracy_score(y_test, pred),
        'Precision': precision_score(y_test, pred),
        'Recall': recall_score(y_test, pred),
        'F1': f1_score(y_test, pred),
        'ROC-AUC': roc_auc_score(y_test, proba)})

base = y_test.mean()
print(f'Mốc so sánh: luôn đoán "tặng mã" cũng đúng {base:.1%}')
display(pd.DataFrame(results).round(3).set_index('Mô hình'))

fig, axes = plt.subplots(1, 3, figsize=(15, 4))
for ax, (name, m) in zip(axes, fitted.items()):
    ConfusionMatrixDisplay.from_estimator(
        m, X_test, y_test, ax=ax, display_labels=['Email thường', 'Tặng mã'], colorbar=False)
    ax.set_title(name)
plt.tight_layout()
plt.show()
```

**📤 Output:**

![CELL 8](/assets/cell8.png)

**📝 Comments:**

> **📊 Reading the key numbers:** Accuracy: Logistic Regression 0.805, Random Forest 0.825, Gradient Boosting 0.815. Recall ranges from 0.953 to 0.973, Precision from 0.816 to 0.826, F1 from 0.879 to 0.892. ROC-AUC: Gradient Boosting 0.786, Logistic Regression 0.779, Random Forest 0.754.

> **⚖️ Comparison and cross-checking:** Accuracy is 6.0 to 8.0 percentage points higher than the 74.5% baseline (always predict "coupon"). Recall is very high (95-97%) but Precision is only about 82%. The ROC-AUC ranking on the test set (Gradient Boosting > Logistic Regression > Random Forest) differs from cross-validation (Logistic Regression first).

> **🔍 Finding causes / errors:** The test set has only 200 rows, of which about 51 customers have label 0, so a few swapped predictions are enough to change the ranking. For Gradient Boosting at threshold 0.5 (figures from Step 9): the model correctly catches 142 of the 149 customers who need a coupon, but recognizes only 21 of the 51 customers with label 0 (about 41%). The model leans toward predicting "coupon" because that is the majority label.

> **💡 Practical meaning:** The model rarely misses customers who need a coupon, but it does not save much yet. About 59% of the customers who should only get a regular email are still sent a coupon. The core goal of the problem (avoiding wasted discounts) is only partly achieved, and looking at accuracy alone would overestimate the result.

---

### 🔹 Step 9: Choose the decision threshold

```python
best_name = 'Gradient Boosting'
proba = fitted[best_name].predict_proba(X_test)[:, 1]

rows = []
for t in [0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9]:
    pred = (proba >= t).astype(int)
    rows.append({
        'Ngưỡng': t,
        'Số mã gửi đi': int(pred.sum()),
        'Gửi nhầm (khách không cần mã)': int(((pred == 1) & (y_test == 0)).sum()),
        'Bỏ sót (khách cần mã)': int(((pred == 0) & (y_test == 1)).sum())})
display(pd.DataFrame(rows).set_index('Ngưỡng'))
```

**📤 Output:**

![CELL 9](/assets/cell9.png)

**📝 Comments:**

> **📊 Reading the key numbers:** On the test set of 200 customers (149 with label 1, 51 with label 0): threshold 0.3 sends 180 coupons (wrong 35, missed 4); 0.5 sends 172 (wrong 30, missed 7); 0.6 sends 167 (wrong 28, missed 10); 0.7 sends 148 (wrong 25, missed 26); 0.8 sends 115 (wrong 15, missed 49); 0.9 sends 62 (wrong 5, missed 92).

> **⚖️ Comparison and cross-checking:** From 0.3 to 0.6, wrongly sent coupons drop by 7 while missed customers rise by 6, a nearly even trade. From 0.6 to 0.7, wrongly sent coupons drop by only 3 but missed customers rise by 16. From 0.8 to 0.9, wrongly sent coupons drop by 10 but missed customers rise by 43. The number of coupons sent at threshold 0.5 is 172, more than the number of customers who truly need one (149), while at threshold 0.7 it is 148, close to 149.

> **🔍 Finding causes / errors:** Because label 1 is the majority, most customers get a high predicted probability (167 of 200 customers have a probability of 0.6 or higher). As a result, raising the threshold within 0.3-0.6 barely changes the outcome, and only from 0.7 upward does it start cutting into the group of customers who truly need a coupon, making missed customers rise quickly.

> **💡 Practical meaning:** Thresholds of 0.5-0.6 suit the case where keeping customers is the priority (only 7-10 missed, at the cost of 28-30 wrongly sent). Threshold 0.7 keeps the number of coupons sent close to the current policy (148 vs. 149) but redistributes them: 25 wrongly sent and 26 missed. Thresholds of 0.8 and above only make sense when each coupon is very expensive. Note that "wrongly sent" and "missed" here are measured against the existing marketing label, not real purchase outcomes, so the final threshold should be chosen based on the cost of a coupon versus the profit of one order.

---

### 🔹 Step 10: Which features matter most

```python
imp = permutation_importance(fitted[best_name], X_test, y_test,
                             scoring='roc_auc', n_repeats=10, random_state=42)
imp_df = pd.Series(imp.importances_mean, index=X.columns).sort_values(ascending=False).head(10)

imp_df[::-1].plot(kind='barh', figsize=(8, 5), color='#4c78a8')
plt.title('10 đặc trưng ảnh hưởng nhiều nhất đến quyết định')
plt.xlabel('Mức giảm ROC-AUC khi xáo trộn đặc trưng này')
plt.tight_layout()
plt.show()
```

**📤 Output:**

![CELL 10](/assets/cell10.png)

**📝 Comments:**

> **📊 Reading the key numbers:** Drop in ROC-AUC when each feature is shuffled: `days_since_last_discount` 0.200, `cart_total_value` 0.085, `saw_checkout` 0.025, `pages_viewed` 0.022, `current_session_duration_sec` 0.018, `customer_conversion_rate` 0.016, `product_category_2` 0.012, `time_spent_deviation` 0.006, `lifetime_purchases_count` 0.005, `cart_items_count_this_session` 0.002.

> **⚖️ Comparison and cross-checking:** `days_since_last_discount` is about 2.4 times the second-ranked feature and about 8 times the third-ranked feature. Cross-checking with the raw data: customers never given a discount receive a coupon 83.8% of the time versus 65.0% for those who have been; new customers receive a coupon 83.2% of the time versus 66.2% for returning customers.

> **🔍 Finding causes / errors:** According to the dictionary, `days_since_last_discount` is a "margin guardrail against discount addiction", so the labeling policy favors customers who are not yet used to discounts. `cart_total_value` reflects the value of the cart. The three columns `is_returning_user`, `lifetime_purchases_count`, `customer_conversion_rate` all have an inverse relationship with the label but low individual scores (0.016 or less), possibly because the three columns all measure how loyal a customer is and therefore share the same role. Features below roughly 0.01 are close to the noise level of the 200-row test set, so `product_category_2` (Night Lipids) and the smaller columns should not be over-interpreted.

> **💡 Practical meaning:** The decision mainly rests on two things: whether the customer is already used to discounts, and how much the cart is worth. This can be turned into a simple business rule: set a cooldown between two discounts, and prioritize coupons for high-value carts. Caution is needed because customers never given a discount receive coupons the most, which can easily create a habit of waiting for discounts. The model does not use age, gender or income, so decisions are not based on personal characteristics.

---

### 🔹 Step 11: Try a prediction for one customer

```python
sample = X_test.sample(1, random_state=7)
p = fitted[best_name].predict_proba(sample)[0, 1]

print(f'Xác suất nên tặng mã giảm giá: {p:.1%}')
print('Quyết định:', 'GỬI MÃ GIẢM GIÁ' if p >= 0.5 else 'GỬI EMAIL THƯỜNG')
print('Đáp án thật trong dữ liệu:', 'Tặng mã' if y_test.loc[sample.index[0]] == 1 else 'Email thường')
display(sample.T.head(12))
```

**📤 Output:**

![CELL 11](/assets/cell11.png)

---

<a id="conclusion"></a>

## 🏁 6. Conclusion

> **🏆 Main results:** All three models beat the "always predict coupon" baseline (74.5%), with accuracy of 80.5-82.5% and ROC-AUC of 0.75-0.79 on the test set. The differences between models are smaller than the fluctuation in cross-validation (ROC-AUC 0.758-0.764, standard deviation 0.016-0.020), so no model can be called clearly better. Logistic Regression matches the more complex models and is a reasonable choice because it is easy to explain. The model catches customers who need a coupon well (recall 95-97%) but recognizes only about 41% of customers who should receive a regular email (Gradient Boosting, threshold 0.5), so the goal of avoiding wasted discounts is only partly achieved.

> **🔑 Key signals:** The decision mainly relies on `days_since_last_discount` (importance 0.200) and `cart_total_value` (0.085), far above the remaining features (below 0.03). Customers never given a discount receive a coupon 83.8% of the time versus 65.0% for those who have been, and new customers receive coupons more often than returning ones (83.2% vs. 66.2%). This fits the "margin guardrail" logic: prioritize coupons for high-value carts and for customers not yet used to discounts.

> **🎚️ Recommended threshold**
>
> - 🎯 **Chosen threshold: 0.6.** This means a discount coupon is sent only when the model gives a "should receive coupon" probability of 60% or higher, and a value email is sent otherwise.
> - 📌 **Reasons:**
>   1. **This is the highest level before missed customers surge.** From 0.6 to 0.7, wrongly sent coupons drop by only 3 (28 to 25) but missed customers rise by 16 (10 to 26). Raising the threshold further trades many customers who truly need a coupon for very few coupons saved.
>   2. **More economical than threshold 0.5 while hardly losing any customers.** Compared with 0.5, threshold 0.6 sends 5 fewer coupons (167 vs. 172), wrongly sends 2 fewer (28 vs. 30), and misses 3 more (10 vs. 7). The total number of wrong decisions is almost unchanged (38 vs. 37 out of 200 customers).
>   3. **Fits the goal of the problem.** The problem aims to avoid discounting people who would buy anyway while still keeping customers who need a push. Threshold 0.6 leans slightly toward saving money without losing a significant number of customers.
> - 🔧 **Adjustment conditions:** If each coupon is very costly, the threshold can be raised to 0.7 (148 coupons sent, close to the 149 customers who truly need one, but missed customers rise to 26). If losing customers is more expensive, keep the threshold at 0.5 (only 7 missed).
> - 📝 **Note:** The difference between 0.5 and 0.6 is only a few customers on a 200-row test set, so this is a reasonable choice rather than an absolute optimum. The final threshold needs to be re-determined once the real cost of a coupon and the profit per order are known.

> **⚠️ Limitations:**
>
> - The label is an existing marketing decision, so the model only imitates that policy. "Wrongly sent" and "missed" are measured against the label, and it is not yet measured whether coupons actually make customers buy more.
> - The dataset is small (1,000 rows) and the test set has only 200 rows (about 51 customers with label 0), so the ranking among models is unstable (it differs between cross-validation and the test set).
> - There are 246 empty-cart sessions (0 items) where `cart_total_value` is still greater than 0, which contradicts the dictionary. These sessions are also not truly "abandoned carts".
> - The model leans toward predicting "coupon" because that is the majority label.
> - Some features with low importance (below 0.01) are within the noise level of the test set and should not be over-interpreted.

> **🚀 Future work:**
>
> - Clarify the 246 empty-cart sessions with the data source, and re-run the model with these sessions removed for comparison.
> - Collect post-email purchase outcome data, run A/B tests and try an uplift model to measure the real effectiveness of discount coupons.
> - Handle the label imbalance (class weights, threshold tuning) to improve the ability to recognize customers who only need a regular email.
> - Use the real cost of a coupon to choose the threshold, and expand the data so results are more stable.