# Data Types — Structured vs Unstructured, Numerical vs Categorical

**Definition:** Two independent axes for classifying data — how it's organized (structured/unstructured) and what its values mean (numerical/categorical).

**Goal:** Know how to recognize data types so you encode and feed them to models correctly.

**Taxonomy:**
Data → Structured / Unstructured → (within structured) Numerical / Categorical → sub-types → encoding strategy

**Structured vs Unstructured**
- Structured: rows + columns, predefined schema (CSV, SQL tables)
- Unstructured: no predefined shape — text, images, audio, video
- Most real-world data is unstructured; most classical ML expects structured

**Numerical**
- Continuous: any value in a range (height, price, temperature)
- Discrete: integers only, countable (purchase count, room count)

**Categorical**
- Nominal: labels with no order (city, color, blood type)
- Ordinal: ordered labels but gaps not uniform (ratings, education level)

---

## Structured vs Unstructured

**What it is:** Whether data has a predefined, consistent shape (rows/columns) or is raw and format-dependent.

**When to use it:** Every time you receive a dataset — determines whether it needs a conversion pipeline before modeling.

**Example:** A spreadsheet of house prices = structured. A folder of listing photos = unstructured. Both describe houses, neither is the same type.

**Trap:** Unstructured data can look "almost structured" (e.g. a CSV of tweets). The content is still unstructured — a string column needs NLP treatment, not direct model input.

---

## Numerical

**What it is:** Features where arithmetic on the values is meaningful — magnitude carries real information.

**When to use it:** Whenever values represent amounts, measurements, or counts.

**Example:** Continuous — 37.5°C vs 20°C, the gap is real. Discrete — 3 purchases vs 7 purchases, still additive.

**Trap:** Numerical-looking data that's actually categorical. Zip codes, phone numbers, user IDs are digits — but averaging them is nonsense. They're nominal labels that happen to be numbers.

---

## Categorical

**What it is:** Features where values are group labels, not magnitudes. Order may or may not exist.

**When to use it:** When values name categories — even if those categories have a natural ranking (ordinal).

**Formula / method:**
- Nominal → one-hot encoding (no fake ordering introduced)
- Ordinal → label/ordinal encoding (preserves rank, avoids feature explosion)

**Example:** Blood type (nominal) — A, B, AB, O, no ordering. Education level (ordinal) — high school < bachelor's < master's, order matters but the gap isn't uniform.

**Trap:** Encoding nominal as raw integers tells the model 3 > 2 > 1 — it invents a fake ordering that doesn't exist. Silently corrupts your features. Also: one-hot encoding a high-cardinality ordinal (20+ levels) explodes your feature space unnecessarily — use ordinal encoding instead.

---

## Interview Questions

**Q1. What's the difference between structured and unstructured data?**
Structured data has a predefined schema — rows and columns where every entry has a known type and position (CSV, SQL). Unstructured data has no predefined shape — the meaning is buried in the raw format (images, text, audio) and needs a conversion pipeline before most ML models can use it.

**Q2. What's the difference between nominal and ordinal categorical data?**
Nominal categories have no natural order — city names, blood types, colors. Ordinal categories have a meaningful order but non-uniform gaps — survey ratings or education levels. The distinction matters for encoding: nominal needs one-hot, ordinal can use label/ordinal encoding.

**Q3. Why can't you encode nominal features as raw integers?**
Assigning integers to nominal categories (red=1, blue=2, green=3) makes the model treat them as having a numeric relationship — green > blue > red. That ordering doesn't exist and silently corrupts the model's learning. One-hot encoding avoids this by giving each category its own binary column.

**Q4. Give an example of numerical-looking data that's actually categorical.**
Zip codes. They're stored as numbers, you can average them, but the average of two zip codes is meaningless — zip codes are nominal labels that happen to use digits. Same for user IDs, phone numbers, product SKUs. Always ask: does arithmetic on this value mean anything?

**Q5. Why does the structured vs unstructured distinction matter for ML pipelines?**
Most classical ML algorithms (linear regression, gradient boosting, SVMs) expect a fixed-shape numerical matrix as input. Unstructured data can't be fed in directly — it needs a conversion step first: embeddings for text, CNN features for images, spectrograms for audio. Misidentifying data type means you skip a necessary pipeline stage.
