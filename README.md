# E-Commerce-Sales-Performance-Analysis-2023-2025
<img width="1517" height="825" alt="Group 1 (1)" src="https://github.com/user-attachments/assets/7dd5a400-548e-43de-8189-c00ae93a4430" />

This project analyzes online retail performance across 2023–2025, covering revenue trends, product performance, order fulfillment status, payment behavior, and marketing referral sources for an electronics-focused e-commerce business.
## 🔍 Overview
The dataset tracks 1.2K orders totaling $1.26M in revenue across seven product categories (Chair, Desk, Laptop, Monitor, Phone, Printer, Tablet). The analysis was built as a single-page interactive dashboard* with filterable date and product panels, combining KPI cards, a trend line, bar charts, and a payment-type donut to give a full operational view of the store's performance.

## Tool Used: 
Microsoft Excel

## 📊 Dashboard Preview 
A single consolidated view covering revenue trend, product performance, order status, payment type, and referral source.

## 🎯 Objectives 
The analysis was guided by the following goals:

- Track overall revenue, order volume, and average order economics
- Understand monthly revenue trend and identify peak/low periods
- Identify which products generate the most revenue
- Assess order fulfillment health, including cancellation and return rates
- Understand how customers pay, and which payment types are most common
- Determine which marketing/referral channels drive the most revenue

## ❓ Business Questions

- What are total revenue, order volume, average order value, and average quantity ordered?
- How does revenue trend month-to-month, and where are the peaks and troughs?
- Which products generate the most revenue?
- What is the cancellation rate, and how does it compare to other order statuses (Returned, Pending, Shipped, Delivered)?
- How are orders distributed across payment types (Online, Cash, Credit Card, Debit Card, Gift Card)?
- Which referral sources (Instagram, Email, Google, Facebook, Referral) generate the most revenue?
- Is order status distribution roughly even, or is one status disproportionately common?
- How close is the revenue gap between the top-performing products?
- Which product sits at the bottom of the revenue ranking, and by how much does it trail the leader?
- Which referral source underperforms relative to the top channels?

## 📚 Dataset Description Source:
E-commerce transactional dataset. Time Period: 2023–2025. Scope: 1.2K orders, $1.26M total revenue.
Data Type: Transactional order data. Key Fields/Columns: Order Date, Product, Order Status, Payment Type, Referral Source, Order Value, Quantity Ordered.

## 🛠 Tools & Technologies Used

- Microsoft Excel
- Power Query (Data Cleaning & Transformation)
- PivotTables
- KPI cards, line/trend chart, horizontal bar charts, donut chart
- Interactive filters for Date (period/month) and Product

## 🧹 Data Cleaning and Preparation
- Removed duplicate records
- Handled missing values
- Corrected data types (dates, currency, numeric fields)
- Standardized inconsistent text formats
- Cleaned trailing spaces and formatting issues
- Verified Month and Year fields for time-based analysis
- Identified anomalies (negative sales values)

## 📈 Key Findings

- Cancellation rate is high enough to be a red flag on its own: 20.8%. Roughly one in five orders placed never completes — this is the single most attention-grabbing number on the dashboard and sits well above what would typically be considered a healthy e-commerce benchmark.
- Cancelled orders are actually the single most common order status, at 250 — ahead of Returned (247), Pending (237), Shipped (235), and even Delivered (231). More orders are cancelled than successfully delivered, which is a serious fulfillment or checkout-experience concern.
- Monthly revenue is volatile, not steadily growing. Revenue swings between roughly $69K and $171K across the year, with a clear peak around mid-year (~$170,616) followed by a sharp drop into the second half — the business is not showing a smooth growth trend.
- Chair and Printer are effectively tied for the top revenue spot ($195,620 and $195,613 respectively — a gap of just $7), with Laptop close behind at $192,127. The top three products are tightly clustered rather than one clear category leader.
- Phone is the weakest product by revenue, at $151,722 — about 22% behind the leading product (Chair), the widest gap in the product ranking.
- Payment type is split almost evenly across five methods, ranging narrowly from 19% to 21% each (Online 21%, Cash 21%, Credit Card 20%, Debit Card 19%, Gift Card 19%) — no single payment method dominates checkout behaviour.
- Instagram is the top referral source by revenue ($275,285), ahead of Email ($261,809), and Google/Facebook, which are essentially tied ($250,441 vs $250,411 — a $30 difference).
Referral (the generic/unattributed source) is the weakest channel, at $226,816 — about 18% behind Instagram, suggesting paid/organic social and email outperform undefined or word-of-mouth referral traffic.
- Average order value ($1.1K) combined with average quantity ordered (2.95) implies a typical per-unit price point in the $350–$400 range, consistent with mid-to-high-ticket electronics and furniture items like laptops and printers.
- Total orders (1.2K) against total revenue ($1.26M) confirms the dataset represents a small-to-mid-size but reasonably high-value electronics/furniture storefront rather than a high-volume, low-price retailer.

## 📊 Key Insights

🚨 Order cancellations are the most urgent issue this dashboard surfaces. At 20.8% — and with Cancelled outnumbering every other order status including Delivered — this isn't a minor operational blemish, it's the store's single biggest revenue leak. Whatever revenue figures appear elsewhere in the dashboard likely understate the store's true demand, since roughly a fifth of placed orders never convert into revenue at all.

📦 Revenue by product is far more balanced than a typical retail long-tail. The gap between the top product (Chair, $195,620) and the bottom product (Phone, $151,722) is only about 22% — every product category is pulling meaningful weight, which is a healthier pattern than a business overly reliant on one hero product.

📣 Instagram and Email are outperforming Google and Facebook, despite Google and Facebook being near-identical to each other. This is a useful signal for marketing spend allocation — the two channels converging at almost the same revenue ($250,441 vs $250,411) suggests they may be reaching overlapping or similarly-sized audiences, while Instagram and Email are finding meaningfully more value per channel.

💳 The near-even payment type split suggests no single payment friction point. With all five payment methods sitting within a 19–21% band, checkout doesn't appear to be pushing customers toward or away from any particular method — any cancellation-rate investigation likely sits elsewhere in the funnel (e.g. shipping cost, delivery time, or inventory issues) rather than at the payment step itself.

## 📉 Notable Trends

- Revenue shows a mid-year peak followed by a steep decline into the back half of the period — worth checking whether this reflects seasonality, a promotional spike, or a demand drop-off that needs addressing.
- The top three products (Chair, Printer, Laptop) and the top three referral sources (Instagram, Email, and the Google/Facebook tie) each cluster tightly together, while the bottom performer in each category (Phone; Referral) trails by a broadly similar ~18–22% margin — a consistent "clustered leaders, single clear laggard" pattern across the dashboard.
- Order status counts decline steadily from Cancelled (250) down to Delivered (231) — every non-delivered status outnumbering Delivered is unusual and reinforces the fulfillment concern raised above.

## 💡 Recommendations

- Treat the 20.8% cancellation rate as the top priority. Investigate root causes — payment failures, delivery time estimates, pricing/shipping cost surprises, or inventory/stock-out issues — since this is actively suppressing realized revenue from $1.2K worth of placed orders down to a smaller delivered total.
- Double down on Instagram and Email, and investigate why Google and Facebook are converging at a lower, near-identical revenue level — this may point to audience overlap or under-optimized ad targeting on the paid channels.
- Investigate the mid-year revenue peak and subsequent decline to determine whether it's repeatable seasonality worth planning around, or a one-time event (promotion, stock event, or demand shock) that shouldn't be assumed to recur.
- Consider a small marketing push behind Phone, the lowest-revenue product, to see whether its ~22% gap versus Chair/Printer reflects genuine lower demand or simply less promotional attention.
- Since payment type isn't the likely driver of cancellations, focus fulfillment-health investigation on shipping, delivery, and stock-availability data rather than checkout/payment UX.

## Conclusion
This project demonstrates the ability to build a single-page interactive dashboard connecting revenue, product, fulfillment, payment, and marketing-channel data into one operational view. Beyond answering the ten core business questions, the analysis surfaces one clear, urgent finding — a 20.8% cancellation rate with Cancelled orders outnumbering Delivered ones — that should shape the business's immediate next steps ahead of any product- or channel-level optimization.
