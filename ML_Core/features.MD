# Customer Churn & Feature Engineering (Practical Notes)

> Purpose: These notes explain churn and features in a simple but technically correct way, with a real-world style example for better understanding.

---

## 1. What is Customer Churn?

**Customer Churn = When a customer leaves a service or stops using a product.**

Simple meaning:
If a customer was active before and is now inactive or cancelled → that is churn.

### Simple Formula

Churn Rate = Customers Lost in Period / Customers at Start of Period

Example:
If VI has 10,000 active users and 700 leave this month:
Churn Rate = 700 / 10,000 = 7%

---

## 2. Why Churn is Important

From a business view:

* Retaining customers is cheaper than getting new ones
* High churn = revenue loss
* High churn = product or service problems

From an ML view:
Churn is a **binary classification problem**:

* 1 = Will churn
* 0 = Will stay

---

## 3. Features (Most Important Part)

Features describe customer behavior and signals. Good features matter more than fancy models.

### 3.1 Behavioral Features (How customer uses the service)

Examples:

* calls_per_day
* data_usage_gb
* days_since_last_call
* active_days_last_30

Why:
If usage drops, churn risk increases.

### 3.2 Engagement Trend Features (Change over time)

These capture decline or growth.

Examples:

* data_usage_last_30_vs_90
* call_count_change_pct
* rolling_7_day_avg_usage

Why:
Declining trend is a strong churn signal.

### 3.3 Financial / Payment Features

Examples:

* days_since_last_recharge
* failed_payment_count
* plan_type
* monthly_spend

Why:
Payment issues strongly relate to churn.

### 3.4 Customer Support / Complaints

Examples:

* complaint_count
* unresolved_complaints
* avg_resolution_time

Why:
More complaints = higher chance of churn.

### 3.5 Product Usage Health

Examples:

* core_feature_usage
* onboarding_completed
* value_feature_adoption

Why:
If customer is not getting value, they leave.

---

## 4. Label Definition (What is Churn?)

Label must be defined clearly.

For Telecom (like VI):
Customer is churned if:

* No recharge for 60 days
  OR
* Number ported to another network

Bad labels = bad model.

---

## 5. Real-World Example (VI – Vodafone Idea)

Let’s take a simple telecom example.

Customer A (VI user):

* Earlier data usage: 10 GB/month
* Now data usage: 2 GB/month
* Complaints last month: 3
* Last recharge: 45 days ago
* Calls per day reduced

Features created:

* data_usage_drop = high
* days_since_last_recharge = 45
* complaint_count = 3
* call_usage_trend = negative

ML model sees pattern:
→ Similar to past customers who left

Model Output:
Churn Probability = 0.85 (High Risk)

Business Action:

* Offer recharge discount
* Give better data plan
* Priority customer support

Goal:
Stop churn before customer actually leaves.

---

## 6. Common Models Used

* Logistic Regression (baseline)
* Random Forest
* XGBoost / LightGBM (very common)

Tree models work very well for churn.

---

## 7. Evaluation Metrics

Do NOT rely only on accuracy.

Important metrics:

* ROC-AUC
* Precision
* Recall
* F1 Score

Business cares about:
"How many real churners are in top high-risk list?"

---

## 8. Feature Leakage (Big Mistake)

Never use future information.

Bad features (leakage):

* port_out_date
* cancellation_reason
* refund_processed

Leakage gives fake high accuracy.

---

## 9. Production View (AI Engineer)

Churn system includes:

* Feature pipelines
* Batch / real-time scoring
* Model monitoring
* Retraining
* Business rules + ML

Not just training a model.

---

## 10. Golden Rule

Better features > Better model.

Trend features > Static features.

Business understanding > Pure ML tricks.

---

## 11. Simple One-Line Summary

Churn modeling predicts which customers are likely to leave by learning from their usage, payment, and behavior trends so businesses can act before they actually churn.

---

(End of Notes)
