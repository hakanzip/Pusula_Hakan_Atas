```markdown
# Talent Academy Data Science Internship Case Study  
**Hakan Ataş**  
hakanokanatas@gmail.com   

---

## About the Project

This project was developed as part of the Talent Academy Data Science Internship program. The objective is to explore and preprocess a physical therapy dataset to make it suitable for machine learning. Although model building is optional, a regression model was implemented for further insights.

---

## Project Structure

```text
Pusula_Hakan_Atas/
├── data/                         # Raw CSV data files
├── images/                       # Data visualization outputs
│   ├── 1_tedavi_sur...scatter.png
│   └── 03_tanilar_t...barplot.png
├── notebook/                     # Jupyter Notebook for analysis
│   └── talent_academy.ipynb
├── requirements.txt              # Python dependencies
└── README.md                     # Project overview and documentation
```

---

## Objective

- Target Variable: `TedaviSuresi`  
- Task: Data cleaning, transformation, and preparation  
- Modeling: Regression applied optionally

---

## Exploratory Data Analysis (EDA)

The dataset contains 2235 observations and 13 variables, including patient demographics, diagnosis types, and therapy details. We explored missing values, outliers, and categorical distributions. Visualizations were saved under the `images/` folder.

---

## Data Preprocessing

Key steps:

- Missing values were handled using `KNNImputer`
- New features were extracted from list-type columns
- Categorical variables were encoded using `LabelEncoding` and `OneHotEncoding`
- Outliers were treated using the IQR method
- Data types were converted appropriately

After these steps, the dataset was transformed into a fully numeric, clean, and ML-ready format.

---

## Optional Modeling

Although not mandatory, an XGBoost regression model was trained. Hyperparameter tuning was performed using both `RandomizedSearchCV` and `GridSearchCV`.

Model performance:

- Test R² Score: 0.69  
- Cross-Validated R² Average: 0.92  
- MAE: ~1.0  
- RMSE: ~2.17

While the model performs very well on training data, test performance is moderate, indicating mild overfitting.

---

## Visualizations

All charts and figures are stored in the `images/` directory:

- Distribution of the target variable (scatter plot)  
- Frequency of diagnosis types (bar plot)  
- Correlation matrix (heatmap)

---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/Pusula_Hakan_Atas.git
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run the notebook:
   ```bash
   jupyter notebook notebook/talent_academy.ipynb
   ```

---

## Requirements

All packages are listed in `requirements.txt`. Main libraries include:

- `pandas`, `numpy`, `matplotlib`, `seaborn`  
- `scikit-learn`  
- `xgboost`

---

## Developer

**Hakan Ataş**  
Data Scientist | Blockchain Researcher  
hakanokanatas@gmail.com  

---

> This project was completed for the Talent Academy Data Science Internship. All code and visualizations are original and based on the provided dataset and instructions.
```
