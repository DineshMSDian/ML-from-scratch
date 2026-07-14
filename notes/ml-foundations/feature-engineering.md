# Feature Engineering

**Definition:** The process of transforming raw data into numerical inputs that make it easier for an ML model to learn patterns.

**Goal:** ML models only understand numbers — feature engineering bridges the gap between real-world data and model-ready input.

**Pipeline:**
Cleaning → Encoding → Scaling → Transformation → Feature Creation → Feature Selection → Model-ready data

**Cleaning**
- Handle missing values (MCAR / MAR / MNAR)
- Eliminate rows or impute (mean, median, mode)

**Encoding**
- Label encoding — integers, good for ordinal
- One-hot encoding — binary columns, good for nominal

**Scaling**
- Min-Max: squeezes to [0, 1]
- Standardization (Z-score): mean=0, std=1

**Transformation**
- Log, square root, Box-Cox — for skewed distributions

**Feature Creation**
- Derived (BMI), date (years at company), polynomial (Area = L × W), interaction (H × W)

**Feature Selection**
- Filter (stats/correlation), Wrapper (subset search), Embedded (Lasso, RF)

---

## Types of Data

**What it is:** The classification of input variables before deciding how to process them.

**When to use it:** Before any preprocessing — the type determines which encoding or scaling method applies.

**Formula / method:**
- Quantitative → Discrete (whole counts) or Continuous (any value in a range)
- Qualitative → Nominal (no order, e.g. Tea/Milk) or Ordinal (ranked, e.g. grades)

**Example:** Classroom strength = Discrete. City temperature = Continuous. Gender = Nominal. Student grade = Ordinal.

**Trap:** Treating ordinal data as nominal forces you to throw away ranking information. Treating nominal data as ordinal (label encoding Tea=0, Milk=1) implies Tea < Milk, which is meaningless and can mislead the model.

---

## Handling Missing Values

**What it is:** Deciding what to do with rows or columns where data is absent.

**When to use it:** Every real dataset — missing values will break most models if left untouched.

**Formula / method:**
- MCAR: missingness is random, safe to drop rows
- MAR: missingness correlates with other columns, impute
- MNAR: missingness is tied to the missing value itself — hardest to handle
- Impute numerical → mean (no outliers) or median (outliers present)
- Impute categorical → mode

**Example:** Salary column has 5% missing, no outliers → fill with mean salary.

**Trap:** Using mean when outliers exist pulls the imputed value away from the actual center — always check the distribution before picking mean vs. median.

---

## Encoding Categorical Values

**What it is:** Converting text/category labels into numbers so a model can process them.

**When to use it:** Any column that is qualitative — label encoding for ordinal, one-hot for nominal.

**Formula / method:**
- Label encoding: each category → an integer (Male=0, Female=1)
- One-hot encoding: each category → its own binary column (1 or 0)

**Example:** Color = {Red, Green, Blue} → one-hot gives three columns: is_Red, is_Green, is_Blue.

**Trap:** Label encoding on nominal data implies an ordering (Red < Green < Blue) that doesn't exist. Models like linear regression or KNN will treat it as numeric magnitude — use one-hot for nominal. One-hot on high-cardinality columns (e.g. 500 cities) explodes dimensionality.

---

## Feature Scaling

**What it is:** Rescaling numerical features so they live on comparable ranges.

**When to use it:** When features have very different magnitudes — e.g. Age (25) vs. Salary (80,000). Required for distance-based models (KNN, SVM) and gradient-based models (neural nets, logistic regression).

**Formula / method:**
- Min-Max: `(x - min) / (max - min)` → output in [0, 1]
- Z-score standardization: `(x - mean) / std` → mean=0, std=1

**Example:** Age=25, min=18, max=60 → Min-Max = (25-18)/(60-18) = 0.167

**Trap:** Min-Max is sensitive to outliers — one extreme value compresses everything else into a tiny range. Use standardization (Z-score) when outliers are present or when the model expects Gaussian-distributed input.

---

## Creating New Features

**What it is:** Deriving additional input columns from existing ones to expose patterns the model can't see directly.

**When to use it:** When raw features don't capture the underlying relationship — e.g. neither Height nor Weight alone predicts health as well as BMI does.

**Formula / method:**
- Derived: BMI = Weight / Height²
- Date: Years_at_company = Current_year - Joining_year
- Polynomial: Area = Length × Width
- Interaction: Height × Weight as a combined signal

**Example:** Instead of feeding a model raw Height and Weight, create BMI — one feature carries the relationship better than two separate ones.

**Trap:** Interaction features and polynomial terms multiply the feature count fast. Without selection afterward, you risk overfitting and a bloated model that's hard to interpret.

---

## Handling Outliers

**What it is:** Deciding what to do with extreme values that sit far from the rest of the distribution.

**When to use it:** Before scaling (outliers warp Min-Max) and before mean imputation (outliers pull the mean).

**Formula / method:**
- Remove: drop rows with extreme values
- Capping: clip values at a threshold (e.g. 99th percentile)
- Winsorizing: replace extremes with the nearest "normal" boundary value (softer than dropping)

**Example:** Salary column: max = ₹10 Cr (one CEO). Winsorize at 99th percentile so that one point doesn't dominate the scaling.

**Trap:** Removing outliers assumes they're errors. In fraud detection or anomaly detection, the outlier *is* the signal — removing it defeats the whole purpose.

---

## Feature Selection

**What it is:** Choosing a subset of features rather than feeding everything to the model.

**When to use it:** When you have many features — more isn't always better; irrelevant features add noise and increase training time.

**Formula / method:**
- Filter: rank by statistics/correlation, cut below threshold
- Wrapper: search over feature subsets, pick the subset with best model performance (expensive)
- Embedded: model itself learns which features matter during training (Lasso shrinks coefficients to 0; Decision Trees / Random Forests rank by impurity reduction)

**Example:** Random Forest feature importance score: if "Bedroom count" scores near 0, drop it.

**Trap:** Filter methods ignore feature interactions — two individually weak features can be powerful together. Embedded methods are often the best balance of cost and quality.

---

## Interview Questions

**Q1. What's the difference between label encoding and one-hot encoding, and when should you use each?**
Label encoding assigns integers to categories — fine for ordinal data where order is real (grades: A=3, B=2, C=1). One-hot encoding creates a binary column per category — necessary for nominal data where no order exists. Using label encoding on nominal data implies a false ranking that can mislead models like linear regression.

**Q2. When would you use median imputation instead of mean imputation?**
When the column has outliers. The mean is pulled toward extreme values, so imputing with it replaces missing data with a biased estimate. The median is resistant to outliers and gives a better sense of the actual center of the distribution.

**Q3. Min-Max scaling vs. Z-score standardization — what's the key difference and when does each apply?**
Min-Max squeezes values into [0, 1] but is sensitive to outliers — one extreme value compresses the rest. Z-score standardization rescales to mean=0, std=1 and handles outliers better. Use Min-Max when you need bounded output (e.g. image pixel values); use Z-score for regression, neural networks, or when the distribution approximates Gaussian.

**Q4. Why can creating new features actually hurt a model?**
More features increase the search space and risk overfitting — especially polynomial and interaction terms, which multiply the feature count quickly. Without feature selection afterward, the model learns noise. The curse of dimensionality also means that more features require exponentially more data to generalize.

**Q5. You're building a fraud detection model and find a salary column with extreme values. Should you remove the outliers?**
No — in fraud detection, outliers are often the actual signal you're trying to find. Removing them would eliminate the exact anomalies the model needs to learn. Instead, preserve them or use a model (like tree-based methods) that's naturally robust to extreme values.
