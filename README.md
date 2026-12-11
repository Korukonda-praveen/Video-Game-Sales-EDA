# 🎮 Video Game Sales Analysis & Market Insights Using Python

## 📌 Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on a Video Game Sales dataset using Python in Google Colab.

The objective is to understand video game sales patterns, explore regional sales performance, analyze popular game genres, identify data quality issues, and extract meaningful insights through statistical analysis and visualization.

## 🎯 Project Objectives

- Understand the structure and characteristics of the dataset.
- Identify and handle missing and inconsistent values.
- Perform data cleaning and preprocessing.
- Analyze sales performance across different regions.
- Identify potential outliers using statistical methods.
- Explore relationships between regional and global sales.
- Generate automated EDA reports using Sweetviz.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Sweetviz | Automated EDA |
| Google Colab | Cloud-based development environment |

## 📂 Project Structure

```text
Video-Game-Sales-EDA/
│
├── Video_Game_Sales_EDA.ipynb
├── vgsales.csv
├── cleaned_dataset.csv
├── sweetviz_report.html
├── Global_Sales_EDA_Report.html
└── README.md
```

*Note: Generated output files are created when the notebook is executed.*

## 🔍 Project Workflow

### Phase 1: Data Understanding (EDA-1)

- Loaded the dataset using Pandas.
- Displayed the first and last 10 records.
- Identified the total number of rows and columns.
- Examined column names and data types.
- Identified categorical and numerical columns.
- Checked inconsistent values and formatting issues.

### Phase 2: Indexing, Filtering & Statistical Analysis (EDA-2 & EDA-3)

- Grouped games by Platform, Genre, Publisher, and Year.
- Compared Action and Sports game records.
- Applied filtering conditions to identify high-value records.
- Calculated mean, median, minimum, and maximum.
- Analyzed standard deviation and quartiles.

### Phase 3: Missing Values & Data Cleaning (EDA-4)

- Identified missing values in each column.
- Calculated missing value percentages.
- Handled missing values using suitable imputation techniques.
- Standardized categorical values.
- Cleaned text formatting and spacing.

### Phase 4: Duplicate Detection & Outlier Analysis (EDA-5 & EDA-6)

- Identified duplicate records.
- Removed duplicate rows.
- Verified duplicate removal.
- Detected potential outliers using the Interquartile Range (IQR) method.

### Phase 5: Data Visualization & Automated EDA (EDA-7)

Created visualizations to explore:

1. Global Sales by Genre (Bar Chart)
2. Total Global Sales by Release Year (Line Chart)
3. Regional Sales Comparison (Bar Chart)
4. Global Sales Distribution by Genre (Box Plot)
5. Correlation Between Regional and Global Sales (Heatmap)

Also generated automated EDA reports using Sweetviz.

## 📊 Key Observations

Based on the analysis:

- Action, Sports, and Shooter genres show strong global sales performance.
- Video game sales increased through the 1990s and 2000s, reaching a peak around 2008–2009.
- North America contributes the highest regional sales, followed by Europe, Japan, and Other regions.
- Regional sales have positive relationships with Global Sales.
- Video game sales distributions are right-skewed, with a relatively small number of highly successful games.

## 📁 Project Outputs

The project generates the following outputs:

- `cleaned_dataset.csv` – Processed dataset.
- `sweetviz_report.html` – Automated EDA report.
- `Global_Sales_EDA_Report.html` – Automated EDA report using Global_Sales as the target feature.

## 🚀 How to Run This Project

**Step 1: Clone the repository**

```bash
git clone https://github.com/Korukonda-praveen/Video-Game-Sales-EDA.git
```

**Step 2: Open Google Colab**

Visit: https://colab.research.google.com/

**Step 3: Upload the notebook**

Upload `Video_Game_Sales_EDA.ipynb` to Google Colab.

**Step 4: Upload the dataset**

Upload `vgsales.csv` to your Google Colab session.

**Step 5: Install the required libraries**

```python
!pip install pandas numpy matplotlib seaborn sweetviz
```

**Step 6: Run the notebook**

Execute all notebook cells in Google Colab to perform the complete Exploratory Data Analysis.

## 📚 Learning Outcomes

Through this project, I strengthened my practical knowledge of:

- Exploratory Data Analysis (EDA).
- Data cleaning and preprocessing.
- Pandas DataFrame operations.
- Statistical analysis.
- Missing value treatment.
- Duplicate detection and outlier analysis.
- Data visualization.
- Automated EDA reporting using Sweetviz.
- Working with Google Colab.

## 👨‍💻 Author

**Korukonda Praveen**

B.Sc. Artificial Intelligence | Aspiring Data Analyst

- GitHub: https://github.com/Korukonda-praveen
- Project Repository: https://github.com/Korukonda-praveen/Video-Game-Sales-EDA

---

⭐ If you find this project useful, consider giving the repository a star!

**Thank you for exploring my project!**
