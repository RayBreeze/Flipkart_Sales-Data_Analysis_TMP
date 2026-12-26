# Flipkart Sales Exploratory Data Analysis (EDA)

## Project Title

**Flipkart Sales Analysis: Exploring Revenue, Product Performance, Customer Satisfaction, and Purchase Trends**
by Samman Das, 5th Sem, Computer Science and Engineering Department

## Brief Problem Statement

The objective of this project is to explore Flipkart order-level sales data and identify patterns that can support better business decisions. The analysis examines how revenue is distributed across orders and product categories, how product prices relate to quantities sold, whether payment methods are associated with different basket values, and how customer ratings vary across categories and time.

The dataset contains **1,000 order records** and the following nine fields: Order ID, Product Name, Category, Price (INR), Quantity Sold, Total Sales (INR), Order Date, Payment Method, and Customer Rating.

A structured Exploratory Data Analysis approach was followed:

- **Univariate analysis** to understand individual variable distributions, central tendencies, spread, outliers, and category proportions.
- **Bivariate analysis** to examine relationships between price and quantity, category and revenue, payment method and order value, and ratings and sales-related variables.
- **Multivariate analysis** to study combined patterns involving category, price tier, quantity, payment method, and customer rating.
- **Temporal analysis** to investigate monthly and quarterly revenue, order frequency, category demand patterns, and rating fluctuations over time.

The analysis was conducted using Python in Jupyter Notebook, primarily with Pandas, NumPy, Matplotlib, Seaborn, and SciPy. Visualizations and descriptive statistics were used alongside exploratory statistical tests to identify patterns and assess whether observed group differences were statistically detectable.

## Summary of Findings

The following findings are calculated from the supplied dataset:

- **Dataset overview:** The dataset contains 1,000 orders across five product categories and six payment methods. The records span 2024, and the initial data-quality inspection found no missing values.
- **Revenue generated:** Total recorded sales amount to approximately **₹7.52 crore**, with an average order value of approximately **₹75,213** and a median order value of approximately **₹57,358**.
- **Revenue concentration:** The highest-value 10% of orders contribute approximately **26.7%** of total revenue. This indicates some concentration in larger transactions, although most revenue is not generated exclusively by this top decile.
- **Category performance:** **Electronics** is the leading category by both order count (**217 orders**) and cumulative revenue (approximately **₹1.73 crore**) in this dataset.
- **Price distribution:** The median unit price is approximately **₹24,650**. The 1.5×IQR screening rule identifies no unit-price observations outside its outlier fences.
- **Quantity purchased:** Orders contain between one and five units, with an average quantity of approximately **3.10 units per order**.
- **Customer ratings:** The average customer rating is approximately **3.01 out of 5**. About **27.2%** of orders have ratings of 4 or above, while approximately **26.9%** have ratings of 2 or below.
- **Category satisfaction:** Home & Kitchen has the highest observed average rating (approximately **3.14**), while Beauty has the lowest (approximately **2.87**). The exploratory Kruskal–Wallis test does not find a statistically significant difference in rating distributions across categories at the 5% significance level (**p ≈ 0.147**).
- **Price and quantity relationship:** The observed Pearson correlation between unit price and quantity sold is approximately **−0.036**, indicating a negligible linear association in this sample. This should not be interpreted as a causal price-elasticity estimate.
- **Payment method and basket value:** Net Banking has the highest observed mean order value (approximately **₹79,638**). However, the Kruskal–Wallis test does not indicate a statistically significant difference in order-value distributions across payment methods (**p ≈ 0.674**).
- **Monthly revenue:** July 2024 is the highest-revenue month in the dataset, with approximately **₹76.37 lakh** in recorded sales.
- **Weekday activity:** Saturday has the highest observed order count among the days of the week.
- **Rating relationships:** The observed relationships between customer rating and both order sales and unit price are negligible in this dataset.

## Business Recommendations

Based on the observed patterns, the following actions are worth investigating:

1. **Review Electronics performance:** Since Electronics leads in both order count and revenue, examine its product-level performance and inventory requirements. Product-level profitability cannot be determined without cost and margin data.
2. **Investigate customer dissatisfaction:** Review low-rated orders, particularly in categories with lower observed average ratings. Product quality, listing accuracy, delivery experience, and after-sales support are possible areas to investigate, but these factors are not directly measured in the dataset.
3. **Avoid unsupported payment incentives:** Net Banking has the highest observed average order value, but the statistical test does not show a significant overall difference between payment groups. More evidence is needed before introducing payment-specific incentives.
4. **Use monthly peaks for provisional planning:** July has the highest observed monthly revenue. Treat this as a pattern in the supplied year, not proof of recurring seasonality. Multiple years of data would be needed to confirm seasonal effects.
5. **Monitor high-value transactions:** The top 10% of orders account for around 26.7% of revenue. Monitoring large transactions can help understand revenue composition and operational requirements.

## Tools and Technologies

- **Python** — programming language used for analysis.
- **Jupyter Notebook** — interactive analysis and documentation environment.
- **Pandas** — data loading, cleaning, transformation, and aggregation.
- **NumPy** — numerical operations.
- **Matplotlib** and **Seaborn** — data visualization.
- **SciPy** — exploratory statistical tests and correlation analysis.

## Repository Structure

```text
flipkart-sales-eda/
├── Flipkart_Sales_EDA.ipynb
├── flipkart_sales(1).csv
├── requirements.txt
└── README.md
```

## How to Run the Project

1. Clone or download this repository.
2. Install the required dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Place the CSV file in the same directory as the notebook.
4. Open `Flipkart_Sales_EDA.ipynb` using Jupyter Notebook or JupyterLab.
5. Run the notebook cells sequentially to reproduce the analysis and visualizations.

## Limitations

- The dataset contains order-level records but no customer identifier, so repeat-purchase behavior and customer lifetime value cannot be analyzed.
- Product cost, discounts, inventory, shipping, and profit data are unavailable; therefore, profitability and operational causes cannot be directly evaluated.
- The data covers one calendar year, which is insufficient to establish recurring seasonal patterns.
- Correlation and group comparisons describe associations and do not establish causation.
- Findings are limited to the supplied dataset and should not automatically be generalized to all Flipkart transactions.

---

**Conclusion:** This EDA provides an overview of sales performance, category contribution, order behavior, payment patterns, customer ratings, and temporal trends in the supplied Flipkart dataset. The findings can guide further investigation, while additional customer, product, cost, and multi-year data would be required for deeper business decisions.
