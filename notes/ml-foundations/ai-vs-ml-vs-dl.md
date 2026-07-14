# AI vs ML vs DL

**Definition:** AI is the broad goal of making machines intelligent; ML and DL are increasingly specific subsets of how to get there.

**Goal:** Understand how the three terms nest inside each other and where learning actually happens in each.

**Pipeline:**
AI (broadest) → ML (learning from data) → DL (learning via neural networks)

**AI**
- Intelligence via rules or learning
- No learning required — can be pure rule-following
- Includes everything below it

**ML**
- Learns patterns from labeled examples + data
- No hand-coded rules; the algorithm figures out the mapping
- Requires data

**DL**
- Neural networks automatically extract features from raw data
- No manual feature engineering needed
- Requires a lot of data

---

## Artificial Intelligence (AI)

**What it is:** The overall goal — making a computer behave intelligently, by any means (rules, search, learning, etc.).

**When to use it:** Use the term "AI" when describing the goal or the field, not a specific technique.

**Example:** A chess engine using hand-coded move rules is AI — no learning involved.

**Trap:** AI ≠ learning. People confuse AI with ML because modern AI is mostly ML-powered, but a rule-based system with zero data is still AI.

---

## Machine Learning (ML)

**What it is:** A subset of AI where the system learns the rules itself by looking at examples + correct answers (labeled data).

**When to use it:** When you have data with labels and want the model to generalize — predict on unseen inputs.

**Example:** Feed 1,000 house price records (size → price) and the model learns the price formula without you writing it.

**Trap:** ML still requires you to hand-pick the features (e.g., "use house size and number of rooms"). The model learns the mapping, not the features.

---

## Deep Learning (DL)

**What it is:** A subset of ML that uses neural networks with many layers — the network learns features automatically from raw data.

**When to use it:** When input is high-dimensional raw data (images, audio, text) and manual feature engineering would be impractical.

**Example:** Feed raw pixel values of cat/dog images; the network figures out edges → shapes → ears/tails on its own.

**Trap:** DL doesn't mean "no training data" — it actually needs *more* data than classical ML, not less. The "no manual examples" framing in the dump refers to no manual feature engineering, not no data.

---

## Interview questions

**Q1. What is the difference between AI, ML, and DL?**
AI is the broadest goal — making machines behave intelligently by any means. ML is a subset that achieves this by learning patterns from labeled data rather than following hand-coded rules. DL is a subset of ML that uses deep neural networks to automatically extract features from raw data, removing the need for manual feature engineering.

**Q2. Can you have AI without ML?**
Yes. A rule-based system — like a chess engine with hand-coded move evaluation — is AI but not ML. ML is just one way to build AI; explicit programming is another.

**Q3. What is the key difference between ML and DL in terms of feature handling?**
In ML, a human engineer manually selects and constructs features from raw data before the model sees it. In DL, the neural network learns to extract its own features from raw input, so this manual step is bypassed.

**Q4. Why does DL require more data than classical ML?**
Deep networks have millions of parameters and many abstraction layers to train. With too little data they overfit — they memorize the training set rather than generalize. Classical ML models have fewer parameters and can generalize with smaller datasets.

**Q5. If someone says "we built an AI system," what follow-up question should you ask?**
Ask whether it uses rules or learns from data. "AI" alone doesn't tell you if there's any learning happening. The answer clarifies whether it's rule-based AI, classical ML, or a deep learning model — three very different engineering choices.

---

*Corrections made:*
- The dump described DL as "we don't manually give examples" — clarified this means no manual *feature engineering*, not no training data. DL still requires large datasets.
