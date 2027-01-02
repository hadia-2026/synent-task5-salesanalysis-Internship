# Superstore Sales & Profitability Analysis

**Data Science Internship · Synent Technologies · Task 5**

An end-to-end retail sales analysis using Python to uncover revenue trends, profitability challenges, and opportunities for sustainable business growth.

---

## Key Performance Indicators

| Business Metric | Result |
|:---|---:|
| Total Sales | 2,297,200.86 |
| Total Profit | 286,397.02 |
| Profit Margin | 12.47% |
| Total Orders | 5,009 |
| Total Customers | 793 |
| Total Units Sold | 37,873 |
| Average Order Value | 458.61 |

## Project Overview

The Superstore business demonstrates strong overall sales growth. However, high discounts, low-margin products, seasonal fluctuations, and regional performance differences present important profitability challenges.

This project uses historical retail sales data to identify these challenges and develop evidence-based business recommendations.

## Dataset

| Attribute | Description |
|:---|:---|
| Source | [Superstore Dataset - Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) |
| Records | 9,994 order lines |
| Original Features | 21 |
| Analysis Period | 2014–2017 |
| Data Format | CSV |

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- GitHub

## Analytical Workflow

1. Data collection and loading
2. Data understanding and quality assessment
3. Data cleaning and preprocessing
4. Feature engineering
5. Exploratory Data Analysis (EDA)
6. Data visualization
7. Business insights and recommendations
8. Analytical validation and result export

---

## Analysis & Visualizations

### 1. Monthly Sales Trends

![Monthly Sales Trend](outputs/monthly_sales_trend.png)

Annual sales increased by **51.41%** between 2014 and 2017. November 2017 recorded the highest monthly revenue of **118,447.82**, with recurring sales peaks toward the end of each year.

### 2. Product Performance

![Top 10 Products](outputs/top_10_products.png)

The Canon imageCLASS 2200 Advanced Copier was the highest-revenue product, generating **61,599.82** in sales. However, high revenue does not always translate into high profitability.

### 3. Category Performance

![Category Performance](outputs/category_performance.png)

| Category | Total Sales | Profit Margin |
|:---|---:|---:|
| Technology | 836,154.03 | 17.40% |
| Office Supplies | 719,047.03 | 17.04% |
| Furniture | 741,999.80 | 2.49% |

Technology leads in revenue and profit, while Furniture requires further profitability improvement.

### 4. Regional Profitability

![Regional Profitability](outputs/regional_profitability.png)

The West region achieved the highest profit margin of **14.94%**, while the Central region recorded the lowest margin of **7.92%**.

### 5. Discount Impact on Profitability

![Discount Impact](outputs/discount_impact.png)

All observed discount levels of 30% and above recorded negative aggregate profit margins, highlighting the importance of effective discount management.

### 6. Correlation Analysis

![Correlation Heatmap](outputs/correlation_heatmap.png)

- Sales and profit: moderate positive correlation (0.48)
- Discount and profit: weak negative correlation (-0.22)
- Quantity and profit: very weak positive correlation (0.07)

---

## Business Challenges & Recommendations

| Business Challenge | Recommended Solution |
|:---|:---|
| Low furniture profitability | Review supplier costs, pricing and promotions. |
| Unprofitable discount levels | Introduce product-specific discount limits. |
| Regional performance differences | Investigate the Central region's pricing and product mix. |
| Seasonal sales fluctuations | Improve demand forecasting and inventory planning. |
| High-revenue, loss-making products | Evaluate products using revenue and profit margin together. |

## Analytical Limitations

This project uses historical sample retail data. Statistical associations do not establish causation. Additional pricing, cost, and operational information would support more detailed business recommendations.

## Repository Contents

- [Jupyter Notebook](notebooks/Superstore_Sales_Analysis.ipynb) — complete analysis and documentation.
- [Analytical Outputs](outputs/) — six CSV tables and six PNG visualizations.
- [Dataset Source](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) — original dataset.

## How to Run the Project

1. Clone or download this repository.
2. Download the original Superstore dataset from Kaggle.
3. Create a `data` folder in the repository root.
4. Place `Sample - Superstore.csv` inside the data folder.
5. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn notebook
```

6. Open the notebook located in the `notebooks` folder.
7. Run all notebook cells in sequence.

## Conclusion

The analysis demonstrates that strong sales growth does not necessarily guarantee strong profitability. Effective discount management, product-level profitability monitoring, regional performance improvement, and inventory planning can support more sustainable business growth.
## Project Presentation

The presentation summarizes the project objectives, analytical methodology, key findings, business insights, and strategic recommendations.

[View Project Presentation](docs/Task5_Superstore_Sales_Analysis.pptx)

---

**Organization:** Synent Technologies  
**Internship:** Data Science  
**Task:** 5 — Sales Data Analysis  
**Level:** Intermediate
