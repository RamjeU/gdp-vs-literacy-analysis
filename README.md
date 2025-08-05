# GDP vs Literacy Rate — Data Science Exploration (2020)

This project explores the relationship between **GDP per capita (PPP)** and **adult literacy rate** across countries using **2020 data from the World Bank**. The goal was to investigate whether higher national income correlates with better literacy outcomes and to practice a range of statistical and data science techniques in Python.

> ⚠️ **Disclaimer**:  
> This is a simple, personal passion project for learning and exploration purposes.  
> It is **not a formal academic study**, and should not be interpreted as peer-reviewed or policy-relevant.  
> The analysis is limited in scope and does not control for confounding socioeconomic factors.

---

## 🔍 What's Inside

This repo contains:
- `analysis.ipynb` – the full Jupyter Notebook with data cleaning, visualization, statistical analysis, and model building
- `Discussion and Interpretation of Results.pdf` – a formal-style written summary of findings, limitations, and future work
- World Bank data files:
  - `API_NY.GDP.PCAP.PP.CD_DS2_en_csv_v2_37774.csv` — GDP per capita
  - `API_SE.ADT.LITR.ZS_DS2_en_csv_v2_37553.csv` — Literacy rate
  - Metadata files for both indicators and countries
- Key result plots:
  - `ScatterGDPvsLit.png` – Scatter plot of GDP vs Literacy
  - `Regressionmodels.png` – Linear vs Polynomial regression fit
  - `PearsonandSpearman.png` – Monte Carlo simulation of correlation
  - `DistributionHistos.png` – Histograms of GDP and literacy distributions

---

## 🧠 Summary of Analysis

- **Correlation Tests**: Pearson and Spearman showed strong positive association
- **Regression Models**: Linear regression was more robust, polynomial regression overfit
- **Chi-Square Test**: GDP and literacy groupings are not independent (p < 0.000001)
- **Monte Carlo Simulation**: Reinforced robustness of correlations
- **K-Fold CV**: Confirmed limited generalization of polynomial model

The analysis suggests a clear but complex relationship between national wealth and literacy, with **diminishing returns at higher income levels**.

---

## 📜 Data Sources

All data was sourced from the [World Bank Open Data portal](https://data.worldbank.org/):

- **GDP per capita (PPP, current international $)**: `NY.GDP.PCAP.PP.CD`
- **Adult literacy rate (% of people ages 15 and above)**: `SE.ADT.LITR.ZS`

---

## 💬 Future Work

This project could be extended with:
- Time-series panel data analysis
- Multi-variable regression with confounding features (e.g. education spending, health)
- Regional segmentation and policy comparison
- Visualization dashboards using Plotly or Tableau

---

## 🧪 Requirements

To run the Jupyter Notebook:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy
````

---

## 🧠 Motivation

This project was born out of curiosity and a desire to apply data science to real-world global issues like education and economic development. It was also an opportunity to practice core statistical and machine learning tools using real data.

---

## 📬 Feedback & Contributions

If you found this interesting or have suggestions for improvement, feel free to fork or open an issue. Collaboration welcome!

---

## 📄 License

This project is released under the MIT License.
