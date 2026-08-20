# Sample Superstore: Sales, Profitability & Discount Analysis

This project was completed during my Data Analyst Internship at **GrowthSkale**. The goal was to perform an exploratory data analysis (EDA) on the Sample Superstore dataset, identify key drivers of sales and profitability, and develop an interactive Power BI dashboard for operational monitoring.

The analysis specifically focuses on identifying unprofitable product segments and understanding how discounting strategies impact our overall margins.

## Key Insights (TL;DR)

* **Overall Performance**: The store generated **$2.30M in sales** and **$286.2K in profit**, achieving an aggregate profit margin of **12.5%** (after cleaning 17 duplicate records, leaving 9,977 transactions).
* **The Discounting Trap**: Zero-discount transactions yield a healthy **29.5% profit margin**. However, profitability drops to **11.8%** at a 20% discount, and turns **net-negative at 30% discounts and above** (reaching as low as -98.7% margin at a 70% discount).
* **High Sales ≠ High Profit**: 
  * **Texas** is the third-highest state by sales ($170K) but represents the largest total loss at **-$25.7K** due to aggressive discounting. Other significant loss-making states include Pennsylvania, Ohio, and Illinois.
  * **Furniture** generates high sales ($741K) but very low profit (**$18.4K**, or ~2.5% margin), whereas **Office Supplies** contributes $122.3K in profit on similar sales.
  * At the sub-category level, **Tables** (-$17.7K), **Bookcases**, and **Supplies** are net-negative despite significant sales volume.
* **Primary Engines**: **Technology** is the most profitable category ($145.4K profit), and the **West** is the strongest region ($725.2K sales, $108.3K profit). **Copiers** represent the single most profitable sub-category ($55.6K).

---

## Project Structure

* [`Samplesuperstoreanalysis_fin.ipynb`]: Jupyter notebook containing the Python-based data cleaning, statistical summaries, and exploratory plots.
* [`Sample_Superstore_Report.pdf`]: Detailed PDF report outlining the problem statement, methodology, findings, and strategic recommendations.
* [`DASHBOARD.pbix`]: Power BI dashboard containing interactive visuals for business monitoring.

* [`SampleSuperstore.csv`]: Raw transaction data.
* [`Final_SampleSuperstore.csv`]: Cleaned transaction data with the engineered `Profit Margin` metric.

---

## Power BI Dashboard

The interactive dashboard (`DASHBOARD.pbix`) provides a one-page overview designed for retail decision-makers:
* **KPI Cards**: Real-time tracking of Total Sales, Total Profit, Total Quantity, and Profit Margin.
* **Geographic Map**: Shows sales distribution across states (helping quickly identify loss-making states like Texas).
* **Treemap**: Displays sub-category sales breakdown.
* **Pie Charts**: Show profit share by product category and sales share by region.
* **Filters**: Slicers to filter all visuals by region (Central, East, South, West).


---

## Methodology & Analysis Workflow

1. **Data Prep & Cleaning**: 
   * Imported the dataset using Pandas.
   * Removed 17 duplicate records.
   * Preserved outliers in sales and profit, as they represent genuine, large-scale commercial transactions rather than data errors.
2. **Feature Engineering**: 
   * Calculated individual transaction profit margins: `(Profit / Sales) * 100`.
3. **Exploratory Analysis**:
   * Evaluated summary statistics and correlations.
   * Visualized relationship between discount levels and profit margins.
   * Grouped sales/profits by Category, Sub-Category, Region, and State.

---

## Recommendations

1. **Discount Governance**: Establish strict discount approval rules. Cap standard discounts at 20%, as aggregate margins turn negative from 30% onwards.
2. **Product Portfolio Recovery**: Create an immediate pricing and promotion recovery plan for Tables, Bookcases, and Supplies.
3. **Regional Strategy**: Investigate Texas, Pennsylvania, Ohio, and Illinois to restructure contract pricing and discount policies.
4. **Metrics Alignment**: Re-align sales incentives away from gross revenue towards net profit/margin to avoid driving unprofitable volume.
5. **Data Enhancement**: Request the addition of order dates and customer/product identifiers in future extracts to allow for trend, cohort, and customer-lifetime-value analysis.
