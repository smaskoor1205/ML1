# 🌍 Project 01 — World Happiness Report EDA
**Pluto Academy AI & ML Internship Program**

---

## 📌 Overview
Exploratory Data Analysis on the **World Happiness Report 2019** dataset from Kaggle. This project identifies patterns in global happiness, visualizes key trends, and generates 5 research-backed insights.

## 📂 Dataset
- **Source:** https://www.kaggle.com/datasets/unsdsn/world-happiness
- **File used:** `2019.csv`
- **Rows:** 156 countries | **Columns:** 9 features

## 🛠️ Tools & Libraries
| Tool | Purpose |
|------|---------|
| Python 3.10 | Core language |
| Pandas | Data loading, cleaning, EDA |
| NumPy | Numerical operations |
| Matplotlib | Chart creation |
| Seaborn | Statistical visualizations |
| Google Colab | Execution environment |

## 📊 What's Inside the Notebook
1. **Data Loading & Inspection** — shape, dtypes, missing values, duplicates
2. **Data Cleaning** — column renaming, null handling, tier categorisation
3. **EDA (5 Questions)**
   - Top 10 & Bottom 10 happiest countries
   - Average stats by happiness tier
   - Correlation analysis between features
   - Countries per happiness tier (distribution)
   - Coefficient of variation — which feature varies the most
4. **6 Visualizations**
   - Bar Chart — Top 15 Happiest Countries
   - Scatter Plot — GDP vs Happiness Score
   - Histogram — Distribution of Happiness Scores
   - Heatmap — Feature Correlation Matrix
   - Pie Chart — Countries by Happiness Tier
   - Line Chart — Feature trends across Top 20 countries
5. **5 Insights Report** — business/research recommendations in plain English

## 🔑 Key Findings
- Nordic countries dominate the top 7 ranks
- GDP per capita is the strongest predictor (r ≈ 0.80)
- Costa Rica outscores much wealthier nations through freedom and social support
- Generosity varies the most across countries (CV ~58%) but has the weakest correlation
- Only ~28% of surveyed countries fall in the "Very High" happiness tier

## 🚀 How to Run
1. Download `2019.csv` from the Kaggle link above
2. Upload to Google Colab
3. Replace the embedded data block with `df = pd.read_csv('2019.csv')`
4. Run all cells (Runtime → Run all)

## 📁 Files
| File | Description |
|------|-------------|
| `project01_world_happiness_eda.ipynb` | Main notebook |
| `chart1_top15_bar.png` | Bar chart output |
| `chart2_gdp_scatter.png` | Scatter plot output |
| `chart3_histogram.png` | Histogram output |
| `chart4_heatmap.png` | Heatmap output |
| `chart5_pie.png` | Pie chart output |
| `chart6_line.png` | Line chart output |

---
*Pluto Academy AI & ML Internship · plutoacademy.in*
