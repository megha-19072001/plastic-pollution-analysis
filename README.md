# Global Plastic Pollution Analysis Using Data Integration and Machine Learning

## Overview

This project analyzes global plastic pollution patterns by integrating environmental, demographic, and economic datasets.  
The goal is to understand how factors such as population and GDP per capita relate to plastic waste generation, recycling behavior, and overall pollution risk across countries.

The project combines **data cleaning**, **data integration**, **exploratory data analysis**, **feature engineering**, **machine learning**, and **geospatial visualization** to derive meaningful insights from country-level data.

\---

## Problem Statement

Plastic pollution is one of the most serious environmental challenges worldwide.  
Different countries contribute to and manage plastic waste differently, depending on factors such as population size, economic development, and waste management practices.

This project aims to:

* integrate multiple datasets related to plastic pollution
* analyze global trends and country-level differences
* identify important variables influencing pollution patterns
* group countries with similar profiles
* build a comparative plastic pollution risk score

\---

## Objectives

* Clean and prepare multiple datasets for analysis
* Standardize country names and merge datasets accurately
* Perform exploratory data analysis to uncover trends and relationships
* Engineer new variables that improve analytical understanding
* Use machine learning techniques to identify influential features
* Cluster countries based on pollution and socioeconomic characteristics
* Create a plastic pollution risk score
* Visualize global pollution risk using a world map

\---

## Datasets Used

This project integrates the following datasets:

1. **Plastic Waste Around the World dataset**  
Contains country-level information related to plastic waste generation and recycling.
2. **World Bank Population dataset**  
Used to incorporate country population into the analysis.
3. **World Bank GDP per Capita dataset**  
Used to study the relationship between economic development and plastic pollution.

> Note: These datasets should be placed inside the `data/` folder for the notebook to run correctly.

\---

## Tools and Libraries

The project was implemented in **Python** using the following libraries:

* pandas
* numpy
* matplotlib
* seaborn
* scikit-learn
* geopandas
* country\_converter

\---

## Project Workflow

The project follows this workflow:

1. Load plastic waste, population, and GDP datasets
2. Clean and standardize country names
3. Merge datasets into a single analytical table
4. Handle missing values using appropriate imputation techniques
5. Perform exploratory data analysis
6. Create engineered features for deeper analysis
7. Apply Random Forest to study feature importance
8. Apply K-Means clustering to group similar countries
9. Create a plastic pollution risk score
10. Visualize country-level risk on a world map

\---

## Machine Learning Methods Used

### 1\. Random Forest

Random Forest was used to evaluate **feature importance** and identify which variables contribute most strongly to plastic pollution patterns.

**Why it was used:**

* Handles nonlinear relationships well
* Works effectively with tabular data
* Provides interpretable feature importance rankings

### 2\. K-Means Clustering

K-Means clustering was used to group countries with similar environmental and socioeconomic profiles.

**Why it was used:**

* Helps discover natural groupings in the data
* Useful for comparative country analysis
* Supports pattern identification without needing labeled outcomes

\---

## Key Analyses Performed

* Country name standardization and mismatch handling
* Data integration across multiple datasets
* Missing value detection and treatment
* Exploratory data analysis with visualizations
* Feature engineering
* Comparative analysis across countries and regions
* Random Forest feature importance analysis
* K-Means clustering
* Plastic pollution risk scoring
* Geospatial visualization using a world map

\---

## Key Findings

* Population shows a strong relationship with total plastic waste generation.
* GDP per capita is associated with differences in per capita plastic waste.
* Countries vary significantly in recycling behavior and waste burden.
* Clustering reveals meaningful groups of countries based on pollution and socioeconomic indicators.
* The risk score helps identify countries facing relatively higher plastic pollution pressure.

\---

## Repository Structure

```text
plastic-pollution-analysis/
│── global\_plastic\_pollution\_analysis.ipynb
│── README.md
│── requirements.txt
│── data/
│   ├── Plastic Waste Around the World.csv
│   ├── API\_SP.POP.TOTL\_DS2\_en\_csv\_v2\_61.zip
│   └── API\_NY.GDP.PCAP.CD\_DS2\_en\_csv\_v2\_46.zip
```

\---

## How to Run the Project

### 1\. Clone the repository

```bash
git clone <your-repository-link>
cd plastic-pollution-analysis
```

### 2\. Install the required libraries

```bash
pip install -r requirements.txt
```

### 3\. Open the notebook

Launch Jupyter Notebook or Jupyter Lab and open:

```bash
global\_plastic\_pollution\_analysis.ipynb
```

### 4\. Run all cells

Run the notebook from top to bottom to reproduce the complete analysis.

\---

## Limitations

* The analysis is based on available country-level data and may not capture local or regional variation within countries.
* Missing values were handled using imputation, which may simplify real-world variation.
* The risk score is a constructed analytical index and depends on the selected variables and methodology.
* Clustering results may vary depending on feature selection and the number of clusters.

\---

## Future Improvements

* Include more recent and time-series datasets
* Explore supervised machine learning approaches for predictive modeling
* Build an interactive dashboard for global plastic pollution analysis
* Refine the risk score using more advanced weighting methods
* Incorporate additional environmental indicators

\---

## Conclusion

This project demonstrates how data integration and machine learning can be used to study a real-world environmental problem.  
By combining plastic waste, population, and GDP datasets, the analysis reveals meaningful global patterns, highlights high-risk countries, and shows how data science can support environmental insight and decision-making.

\---

## Author

**Megha Varghese**

M.Sc. Data Science  
Christ University, Yeshwanthpur Campus

