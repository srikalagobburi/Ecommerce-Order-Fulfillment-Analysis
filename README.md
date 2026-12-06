#  E-Commerce Order Fulfillment & Delivery Performance Analysis

🔗 Live Google Sheets Dashboard: https://docs.google.com/spreadsheets/d/1pPJmlXNyoMw-0Uh1UaPZIerrfOinBC22GaCiIhOmiSI/edit?gid=0#gid=0

![Dashboard Preview](dashboard.png)

 Project Overview
An end-to-end supply chain and order fulfillment analysis of **10,999 e-commerce transactions** conducted in **Google Sheets & Microsoft Excel**. The objective of this project is to uncover the root causes of delivery delays, evaluate customer care call loads on satisfaction ratings, and identify payment-related Return-to-Origin (`RTO`) risks.

---

 Business Objectives
1. **Delivery Bottleneck Analysis:** Evaluate on-time vs. delayed delivery rates across shipping modes (`Flight`, `Road`, `Ship`) and warehouse blocks (`A–F`).
2. **Discount & Fulfillment Impact:** Determine whether promotional discounts create order surges that cause shipping delays.
3. **Customer Experience Evaluation:** Analyze how customer support call frequency affects customer satisfaction ratings.
4. **Payment & Return (RTO) Risk:** Compare delivery success vs. `rto_returned` rates between `COD` and `Prepaid` orders.

---

 Key Insights & Findings
* **Uniform 59.67% Delay Rate:** Out of 10,999 orders, **6,563 orders (59.67%)** arrived late. Delay rates were nearly identical across all shipping modes (`Flight`: 60.16%, `Ship`: 59.76%, `Road`: 58.81%) and warehouse blocks (`58.65% – 60.23%`), proving transit mode and warehouse location are not the primary bottlenecks.
* **Promotional Discounts Drive Delays:** Delayed orders had an average discount of **18.66%**, compared to just **5.55%** for on-time orders—showing that heavy discount campaigns overwhelm fulfillment capacity.
* **High Support Load with Stagnant Ratings:** Over **61.6% of orders (6,774)** required **3 to 4 customer care calls**, while average customer ratings remained flat at **2.99 / 5.0** across all call levels.
* **100% of Returns Originate from COD:** Cash on Delivery (`COD`) orders accounted for **100% of all returned orders (2,462 RTOs; 37.36% COD return rate)**, whereas **Prepaid** orders achieved a **100% delivery success rate** (4,409 delivered, 0 returns).

---

 Actionable Business Recommendations
1. **Align Fulfillment Capacity with Discount Campaigns:** Add warehouse staffing buffers and staggered dispatch schedules whenever promotional discounts exceed **10%** to reduce the 59.67% delay spike.
2. **Mitigate COD Return (RTO) Losses:** Implement automated OTP/IVR verification for high-risk COD orders and offer small checkout incentives (e.g., ₹20–₹50 off) to encourage Prepaid conversions.
3. **Proactive Delivery Tracking Alerts:** Send automated SMS/WhatsApp transit updates to reduce repeat customer care inquiries (3–4 calls per order).

---

## 🛠️ Tools & Techniques Used
* **Tools:** Google Sheets, Microsoft Excel
* **Techniques:** Data Cleaning, Pivot Tables, Feature Engineering (`Delivery_Status`), KPI Aggregation, Interactive Dashboard Design 
