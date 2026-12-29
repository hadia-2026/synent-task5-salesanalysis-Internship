\# Superstore Sales \& Profitability Analysis



\## Project Overview



This project was developed as Task 5 (Sales Data Analysis)

for the Synent Technologies Data Science Internship.



The project analyzes retail sales data from 2014 to 2017

to evaluate business performance, identify profitability

challenges, and provide actionable business recommendations.



\## Business Problem



Despite strong overall sales performance, the business

experiences profitability challenges associated with

high discounts, low-margin products, seasonal fluctuations,

and regional performance differences.



\## Project Objectives



\- Analyze monthly revenue trends.

\- Identify top-performing products and categories.

\- Evaluate regional sales and profitability.

\- Examine the relationship between discounts and profit.

\- Identify business problems and recommend solutions.



\## Dataset



\- Source: \[Superstore Dataset - Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

\- Original records: 9,994

\- Original columns: 21

\- Analysis period: January 2014 - December 2017

\- File format: CSV



The original dataset is available through the source link

and is not redistributed in this repository.



\## Tools and Technologies



\- Python

\- Pandas

\- NumPy

\- Matplotlib

\- Seaborn

\- Jupyter Notebook

\- GitHub



\## Project Methodology



1\. Data collection and loading

2\. Data quality assessment

3\. Data cleaning and preprocessing

4\. Feature engineering

5\. Exploratory Data Analysis (EDA)

6\. Data visualization

7\. Business insights and recommendations

8\. Exporting and validating analytical results



\## Key Performance Indicators



| Metric | Result |

|---|---:|

| Total Sales | 2,297,200.86 |

| Total Profit | 286,397.02 |

| Total Orders | 5,009 |

| Total Customers | 793 |

| Total Units Sold | 37,873 |

| Profit Margin | 12.47% |

| Average Order Value | 458.61 |



\## Key Findings



\- Sales increased by 51.41% between 2014 and 2017.

\- November 2017 recorded the highest monthly sales.

\- Technology was the highest-performing category

&#x20; by sales and profit.

\- Furniture achieved a low profit margin of 2.49%.

\- The West region achieved the highest regional

&#x20; profit margin of 14.94%.

\- The Central region recorded the lowest regional

&#x20; profit margin of 7.92%.

\- Observed discount levels of 30% and above

&#x20; recorded negative aggregate profit margins.

\- High revenue does not necessarily indicate

&#x20; high profitability.



\## Visualizations



\### Monthly Sales Trend



!\[Monthly Sales Trend](outputs/monthly\_sales\_trend.png)



\### Category Performance



!\[Category Performance](outputs/category\_performance.png)



\### Discount Impact on Profit



!\[Discount Impact](outputs/discount\_impact.png)



Additional visualizations:



\- \[Top 10 Products](outputs/top\_10\_products.png)

\- \[Regional Profitability](outputs/regional\_profitability.png)

\- \[Correlation Heatmap](outputs/correlation\_heatmap.png)



\## Business Recommendations



\- Establish product-specific discount limits based

&#x20; on profitability.

\- Review pricing and supplier costs in the Furniture

&#x20; category.

\- Investigate profitability challenges in the Central

&#x20; region.

\- Improve inventory planning for historically

&#x20; high-demand periods.

\- Prioritize profitability alongside sales revenue.

\- Monitor business performance regularly using KPIs.



\## Analytical Limitations



This analysis is based on historical sample retail data.

Observed relationships between discounts and profitability

do not establish causation. Additional cost, pricing,

and operational information would improve the analysis.



\## Repository Structure



\- `notebooks/` - Complete Jupyter Notebook

\- `outputs/` - Analytical CSV tables and PNG visualizations

\- `data/` - Local dataset directory, excluded from Git

\- `README.md` - Project documentation



\## How to Run the Project



1\. Clone or download the repository.

2\. Download the dataset from the Kaggle source link.

3\. Create a `data` folder in the repository.

4\. Place `Sample - Superstore.csv` inside that folder.

5\. Install the required Python libraries:



```bash

pip install pandas numpy matplotlib seaborn notebook

```



6\. Open `notebooks/Superstore\_Sales\_Analysis.ipynb`

&#x20;  using Jupyter Notebook.

7\. Run all notebook cells in sequence.



\## Conclusion



The analysis identified important opportunities to improve

profitability through better discount management,

product-level performance monitoring, regional strategies,

and inventory planning.



\## Internship Information



\- Organization: Synent Technologies

\- Internship: Data Science

\- Task: 5 - Sales Data Analysis

\- Level: Intermediate

