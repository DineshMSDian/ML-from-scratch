# Cross-Validation — What, Why, How & Types

**Definition:** A resampling technique that rotates every row through validation exactly once, giving a more reliable and data-efficient estimate of model performance than a single fixed split.

**Goal:** Solve two problems with fixed validation splits — data waste and high-variance (noisy) performance estimates.

**Pipeline:**
Training Data → Split into K Folds → Train K times (rotate val fold) → Average K scores → Report mean ± std dev → Retrain final model on all training data

**Why it exists**
- Fixed val split wastes data — small datasets can't afford to lose 15%
- Single split = noisy estimate — depends heavily on which rows you happened to pick

**How it works**
- Split training data into K equal folds
- Each round: one fold = validation, remaining K-1 folds = training
- Average K scores = final performance estimate
- Report std dev too — high std dev = unstable model
- Final model retrained on ALL training data after CV is done

**Types**
- K-Fold: default, K=5 or K=10
- Stratified K-Fold: preserves class distribution per fold
- Leave-One-Out (LOO): K=N, one row per val fold
- Time Series Split: keeps temporal order, training window grows forward

---

## K-Fold

**What it is:** Split data into K equal folds, train K times rotating which fold is validation, average the scores.

**When to use it:** Default choice for most problems with reasonably sized tabular data. K=5 or K=10 are standard.

**Example:**
```
K=5:
[F1][F2][F3][F4][F5]
 V   T   T   T   T  → score 1
 T   V   T   T   T  → score 2
 T   T   V   T   T  → score 3
 T   T   T   V   T  → score 4
 T   T   T   T   V  → score 5

Final = mean(score 1..5), report std dev
```

**Trap:** Shuffles rows randomly — catastrophic for time-series data where future rows would leak into training. Use Time Series Split instead.

---

## Stratified K-Fold

**What it is:** K-Fold that preserves the class distribution of the full dataset in every fold.

**When to use it:** Any classification problem. Should be the default over plain K-Fold for classification, especially with imbalanced classes.

**Example:** Dataset is 90% class A, 10% class B. Plain K-Fold could produce a fold that's 100% class A — model never validates on class B. Stratified K-Fold ensures every fold is ~90/10.

**Trap:** Forgetting to use it on imbalanced datasets. A fold with no minority class examples gives a misleading validation score — the model looks great because it never had to predict the hard class.

---

## Leave-One-Out (LOO)

**What it is:** K-Fold where K = N — every single row gets its own validation fold. Train N models total.

**When to use it:** Very small datasets (dozens of rows) where every data point is too precious to exclude from training.

**Formula / method:** N training rounds; each trains on N-1 rows, validates on 1.

**Trap:** Extremely compute-expensive for large N. Also, variance across rounds can be *higher* than standard K-Fold because each validation set is a single point — not always the most reliable estimate despite maximum data usage.

---

## Time Series Split

**What it is:** CV variant that respects temporal order — training data is always earlier in time than validation data.

**When to use it:** Any time-ordered data: stock prices, sensor readings, user behavior logs, demand forecasting.

**Example:**
```
Split 1: Train [T1..T3] → Val [T4]
Split 2: Train [T1..T4] → Val [T5]
Split 3: Train [T1..T5] → Val [T6]
```
Training window grows; validation always steps forward.

**Trap:** Using standard K-Fold on time series shuffles rows randomly → model trains on future data to predict the past → catastrophic leakage. Scores look great, model fails completely in production.

---

## Leakage Inside CV Folds

**What it is:** Fitting preprocessors on the full training data before the CV loop, so each fold's validation portion has already influenced the scaler/imputer/encoder.

**When to use it:** Always check — this is the most common CV implementation mistake.

**Formula / method:** Use `sklearn Pipeline` + `cross_val_score`. The pipeline ensures preprocessing is fit on each fold's training portion only, then applied to that fold's validation portion. Never fit outside the loop manually.

**Example:** Fitting `StandardScaler` on all training data before CV → scaler's mean and variance include the validation fold's values → the split is fake, validation is no longer unseen.

**Trap:** Doing CV manually with a for-loop and fitting the scaler once outside it. Looks correct, silently leaks. Always wrap preprocessing in a Pipeline.

---

## Interview Questions

**Q1. What two problems does cross-validation solve compared to a single fixed validation split?**
First, data waste — small datasets can't afford to lose 15% to a fixed val split; CV uses every row for training in K-1 of K rounds. Second, high-variance estimates — a single split score depends heavily on which rows you picked; averaging K scores gives a much more stable and reliable performance estimate.

**Q2. Why should you use Stratified K-Fold instead of plain K-Fold for classification?**
Plain K-Fold splits randomly, so folds may not reflect the true class distribution — an imbalanced dataset could produce folds with no minority class examples at all. Stratified K-Fold guarantees each fold mirrors the overall class ratio, making validation scores meaningful for every class.

**Q3. Why is standard K-Fold wrong for time series data?**
K-Fold shuffles rows randomly, which means a model can train on future data points to predict past ones — pure leakage. Time Series Split fixes this by always keeping training data earlier in time than validation data, with the training window growing forward with each split.

**Q4. What is leakage inside CV folds and how do you prevent it?**
It happens when preprocessors (scalers, imputers) are fit on the full training data before the CV loop — the validation fold's distribution has already influenced the transformer, so it's no longer truly unseen. Prevention: wrap all preprocessing in an sklearn Pipeline and run it with cross_val_score, which fits the pipeline inside each fold on training data only.

**Q5. After running cross-validation, what do you actually deploy — one of the K models or something else?**
None of the K models. CV is purely an evaluation mechanism. Once you've confirmed the model performs well via CV scores, you retrain a fresh model on all available training data (all K folds combined) and deploy that — it's seen more data than any single fold-model and should generalize better.
