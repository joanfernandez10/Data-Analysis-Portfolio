
# Joan Fernandez – Data Analyst Portfolio

Puedes acceder a la versión en español [aquí.](https://github.com/joanfernandez10/Analista-de-Datos-Portfolio/blob/main/LE%C3%89ME)


## About

I'm an Economist and Data Analyst with five years of professional experience working with data. My background in economics has given me a strong analytical foundation, while my professional experience has allowed me to develop practical skills in data analysis, reporting, and business intelligence.

I have experience working with SQL, Python, Power BI, Excel, and data transformation tools. I enjoy working with data to identify patterns, uncover insights, and support better decision-making. I'm particularly interested in transforming raw data into clear and actionable information that can help businesses understand their performance and improve their processes.

Throughout my career, I have developed strong analytical and problem-solving skills, combining quantitative analysis with a practical understanding of business needs. I am comfortable working both independently and as part of a team, and I continuously look for opportunities to improve my technical skills and learn new tools and techniques.

This portfolio showcases data analysis projects, including SQL-based data exploration and analysis, data cleaning and quality assessment, and projects developed with Python and Power BI.

My CV is available [here.](https://github.com/joanfernandez10/Data-Analysis-Portfolio/blob/main/Joan%20Fern%C3%A1ndez%20-%20CV.docx) 

This is a repository to showcase skills, share projects and track my progress in Data Analytics / Data Science related topics.


## Table of Contents

- [About](#About)
- [Portfolio Projects](#portfolio-projects)
   * SQL
     * [Analyzing the Factors Associated with Poor Customer Reviews on Olist](#Analyzing-the-Factors-Associated-with-Poor-Customer-Reviews-on-Olist)
     
     * link2
   * Power BI
  
     * link1
     
     * link2
   * Python
     * [Replicating Rodrik (2008): The Real Exchange Rate and Economic Growth](#replicating-rodrik-2008-the-real-exchange-rate-and-economic-growth)

     * [Long-Term Trends in Registered Employment in Argentina](#Long-Term-Trends-in-Registered-Employment-in-Argentina)

   * R
     * link1
     
     * link 2
- [Education](#Education)
- [Contacts](#Contacts)

## Portfolio Projects

In this section I will list data analytics projects briefly describing the technology stack used to solve cases.

### Analyzing the Factors Associated with Poor Customer Reviews on Olist 

**Code:** [`Olist Brazilian E-Commerce Analysis.sql`](https://github.com/joanfernandez10/Porfolio-Projects/blob/main/OLIST%20E-COMMERCE%20ANALYSIS.sql)

**Goal:** To identify the factors most strongly associated with poor customer reviews and determine which of them represent potential areas for improvement for Olist.

**Description:** The project focused on analyzing the Olist Brazilian E-Commerce dataset, which contains information on orders, customers, sellers, products, payments, deliveries, and customer reviews. The analysis involved data exploration, data quality checks, and SQL-based analysis of factors potentially associated with customer satisfaction, including delivery time, late deliveries, freight costs, product categories, payment methods, installments, order value, sellers, and geographical distance.

**Skills:** SQL, data exploration, data quality analysis, data aggregation, CTEs, window functions, date and time analysis, data analysis.

**Technology:** SQLite, SQL, DB Browser for SQLite.

**Results:** The analysis found that delivery time was the clearest actionable factor associated with customer satisfaction. Approximately 8.11% of deliveries occurred after the estimated delivery date, but around 60% of negative reviews were associated with deliveries that took longer than the overall average delivery time. Other factors, such as product price, geographical distance, payment installments, freight costs, product categories, and sellers, showed weaker or less actionable associations with review scores. The results suggest that reducing delivery times could be one of the most effective ways for Olist to improve customer experience and review scores.

### Replicating Rodrik (2008): The Real Exchange Rate and Economic Growth

**Code:** [`Replicating Rodrik (2008) Table 1.ipynb`](https://github.com/joanfernandez10/Porfolio-Projects/blob/main/REPLICATION-Rodrik%20(2008)-Table%201.ipynb)

**Goal:** To replicate Table 1 of Rodrik (2008) in order to learn the exact methodology used in this highly influential academic publication, and then apply it to a more recent dataset to analyze, with up-to-date empirical evidence, the relationship between the real exchange rate and economic growth.

**Description:** The project replicated Table 1 of Rodrik (2008) using Penn World Table 6.2 data. It involved loading and exploring the data, cleaning and preprocessing it, building five-year averages of the real exchange rate and real GDP per capita, and computing initial income and annualized growth rates. A Balassa-Samuelson regression was then estimated to derive an undervaluation index (the residual between the actual and the income-predicted real exchange rate), and its distribution was visualized. Finally, six growth regressions with country and period fixed effects and heteroskedasticity-robust standard errors were run across different samples (all countries, developed, developing, pre-1980 and post-1980), and the results were formatted as a publication-style table.

**Skills:** data cleaning, data transformation, panel data analysis, fixed-effects regression, econometric modeling, data visualization, replication of academic research.

**Technology:** Python, Pandas, NumPy, Statsmodels, Matplotlib.

**Results:** The analysis reproduced Table 1 of Rodrik (2008) almost exactly. Consistent with the original paper, the estimates show a positive relationship between currency undervaluation and economic growth, which is stronger for developing countries. Having validated the methodology, the next step is to apply it to a more recent dataset.

You can consult Rodrik's original paper [here.]([https://github.com/joanfernandez10/Porfolio-Projects/blob/main/DANI%20RODRIK%20-%20The%20Real%20Exchange%20Rate%20and%20Economic%20Growth-%202008.pdf](https://github.com/joanfernandez10/Files/blob/main/2008b_bpea_rodrik.pdf))

### Long-Term Trends in Registered Employment in Argentina

**Code:** [`Registered-Employment-Argentina.ipynb`](https://github.com/joanfernandez10/Porfolio-Projects/blob/main/Registered-Employment-Argentina.ipynb)

**Goal:** To build an automated report that analyzes the long-term evolution of formal (registered) employment in Argentina, relating it to population and overall economic activity (GDP).

**Description:** The project builds a fully reproducible report on registered employment in Argentina using official public data from the Ministry of Labor and INDEC. It involved loading and cleaning several Excel sources with inconsistent layouts (monthly, quarterly and annual series), unifying historical and updated population projections, aggregating monthly data into annual averages, and merging employment, population and GDP series. The analysis covers the total evolution of registered workers, their composition by occupational category (private, public, domestic service, self-employed, monotributo), employment as a share of total and working-age population (15–64), the sectoral and provincial distribution of employment, and the relationship between GDP and private registered employment through base-100 indices and employment-GDP elasticities. The report can be updated by simply replacing the source file names with the most recent releases.

**Skills:** data cleaning, data wrangling, time series analysis, data merging, indicator construction, elasticity analysis, data visualization, process automation.

**Technology:** Python, Pandas, NumPy, Matplotlib, Regular Expressions (re), Jupyter Notebook.

**Data sources:** Ministry of Labor (registered employment statistics), INDEC (population projections and GDP supply and demand tables).

## Education

University of CEMA, Argentina: Master's degree in Economics (pending thesis), 2026

University of Buenos Aires, Argentina : Bachelor's degree in Economics, 2023
 
## Contacts
* LinkedIn: [@JoanFernández](https://www.linkedin.com/in/joan-t-fernandez/)
* Email: [joanfernandez10@gmail.com](mailto:tuemail@gmail.com)

