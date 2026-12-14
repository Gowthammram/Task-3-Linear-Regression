# House Price Prediction — Simple & Multiple Linear Regression

Implementation and evaluation of **Simple Linear Regression** and **Multiple Linear Regression** on the House Price Prediction dataset (**545 rows × 13 columns**) using Python, Pandas, NumPy, Matplotlib, and Scikit-learn.

> **Project:** Elevate Labs AI & ML Internship — Task 3  
> **Objective:** Build, visualize, evaluate (MAE, MSE, R²), and compare Simple vs. Multiple Linear Regression models on the same unseen test split without data leakage.

---

## Project Structure

```text
Task-3-Linear-Regression/
├── data/
│   └── housing.csv                         # House price dataset (545 rows x 13 columns)
├── notebooks/
│   └── linear_regression.ipynb             # Complete Linear Regression notebook
├── screenshots/
│   ├── simple_linear_regression.png        # Test scatter plot + fitted regression line
│   ├── multiple_linear_regression.png      # Actual vs. Predicted scatter plot (5 features)
│   └── model_comparison.png                # Side-by-side MAE and R² bar chart
├── .gitignore
├── requirements.txt
└── README.md
```

---

## Tools & Libraries

- **Python 3.11.7** (VS Code & Jupyter Notebook)
- **Pandas (`3.1.2`) & NumPy (`2.4.6`)** — data loading, missing-value checks, correlation analysis, and error tables
- **Matplotlib (`3.11.2`)** — scatter plots, regression line visualization, and model comparison charts
- **Scikit-learn (`1.9.1`)** — `train_test_split`, `LinearRegression`, `mean_absolute_error`, `mean_squared_error`, `r2_score`
- **Jupyter (`1.1.1`), IPyKernel (`7.4.0`), nbformat (`5.11.1`)**

---

## Dataset & Methodology

1. **Dataset Inspection:** Loaded `data/housing.csv` (`545` houses, `13` columns) with continuous target `price` (`1,750,000` to `13,300,000`, mean `4,766,729.25`, median `4,340,000`).
2. **Preprocessing:** Verified `0` missing cells and `0` duplicate rows across all columns. Selected the `5` numerical input features (`area`, `bedrooms`, `bathrooms`, `stories`, `parking`), with `area` showing the strongest correlation with `price` (`0.536`).
3. **Train-Test Split:** Used an `80/20` split (`test_size=0.2, random_state=42`) producing `436` training houses and `109` unseen test houses—reused identically for both models to ensure a fair comparison.
4. **Simple Linear Regression (`area` only):**
   $$\text{price} = 425.73 \times \text{area} + 2,512,254.26$$
5. **Multiple Linear Regression (all 5 numerical features):**
   - Intercept (`c`): `51,999.68`
   - Coefficients: `bathrooms` (`1,185,731.71`), `stories` (`495,100.76`), `parking` (`337,660.83`), `bedrooms` (`151,246.75`), `area` (`308.87`)

---

## Evaluation & Model Comparison (109 Test Houses)

| Metric | Simple Linear Regression | Multiple Linear Regression | Change |
|---|---:|---:|---:|
| Features Used | `1` (`area`) | `5` (all numerical) | `+4` features |
| MAE | `1,474,748.13` | `1,127,483.35` | `-23.55%` |
| MSE | `3,675,286,604,768.19` | `2,292,721,545,725.36` | `-37.62%` |
| R² Score | `0.2729` | `0.5464` | `+0.2735` |
| MAE (% of Mean Test Price `5,007,536.70`) | `29.45%` | `22.52%` | `-6.93` pts |

- **Overall Finding:** Multiple Linear Regression outperforms Simple Linear Regression across all three metrics and produces closer predictions on **`78` out of `109` test houses** (`71.6%`).
- **Limitation:** Even the 5-feature model leaves `45.4%` of test price variance unexplained (`R² = 0.5464`), largely because categorical features (`airconditioning`, `prefarea`, `mainroad`, `guestroom`, `basement`, `hotwaterheating`, `furnishingstatus`) were excluded in this numerical baseline.

---

## Visualizations

| Simple Linear Regression | Multiple Linear Regression |
|---|---|
| ![Simple Linear Regression](screenshots/simple_linear_regression.png) | ![Multiple Linear Regression](screenshots/multiple_linear_regression.png) |

| Model Comparison (MAE & R²) |
|---|
| ![Model Comparison](screenshots/model_comparison.png) |

---

## Setup & How to Run

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace notebooks/linear_regression.ipynb
```
