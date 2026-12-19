# GDP-Unemployment
Analysis of the relationship between GDP and unemployment across income groups, using World Bank data, Python, and data visualization.

## Objectives
- To examine how GDP growth relates to unemployment
- To compare the relationship across income groups (low, lower-middle, upper-middle, high)

## Dataset
- Source: [World Bank Open Data](https://data.worldbank.org/)
- Indicators: GDP growth, total unemployment (% of labour force)
- Period covered: 1960-2025

## Methodology
1. Installed relevant libraries such as seaborn, matplotlib and more
2. Imported the data from World Bank Open Data
4. Data cleaning (missing values, filtering countries/regions)
5. Grouping countries by income classification
6. Analysis and visualization in Python (pandas, matplotlib/seaborn)

## Key Findings
- Global GDP is extremely unevenly distributed, spanning about six orders of magnitude, from roughly $10⁸ to over $10¹⁴
- The US has led in GDP throughout, but China's rise since the mid-1990s is the dominant story, while India's growth is real but far smaller in absolute terms.
- Unemployment rates are right-skewed. Most countries cluster at low-to-moderate rates (about 4-8%), while a small number of countries have very high rates of 20-33%.
- The US unemployment rate is highly cyclical, swinging with recessions, while India's was nearly flat for almost three decades and China's drifted up gently. By 2025 all three converge at about 4-5%.
- Larger economies tend to have slightly lower unemployment, but the relationship is weak. GDP size explains very little of the variation in unemployment across countries.
- Growth and unemployment move together in the way Okun's law predicts, but only in richer economies. The negative correlation between GDP growth and the change in unemployment strengthens steadily with income group, from essentially zero in low-income countries to moderate in high-income ones.
- Unemployment responds more to GDP growth the richer the country is. A 1 percentage point rise in growth lowers unemployment by about 0.03 pp in high-income countries, but by almost nothing in low-income ones.
- The regression confirms that unemployment responds to GDP growth in high-income countries, and that this response is significantly weaker in low-income and lower-middle-income countries. The difference in slopes is statistically significant even with country-clustered standard errors.

## Visualizations
![heatmap](images/heatmap.png)
*Figure 1: Relationship between GDP growth and unemployment across income groups, 2020.*
![different income groups](images/income_groupwise.png)\
*Figure 2: Correlation between GDP and Unemployment across different income groups, 2020.*

## Tools Used
Python, Jupyter Notebook, pandas, matplotlib

## How to Run
1. Clone this repository
2. Install dependencies: `pip install pandas matplotlib seaborn`
3. Open the notebook in Jupyter and run all cells

## Author
Gauri Shukla 
