# Supervised vs Unsupervised vs Reinforcement Learning

**Definition:** Three paradigms of ML that differ in what data/signal is available during training.

**Goal:** Know which learning setup fits a given problem — labeled data, raw data, or an interactive environment.

**Taxonomy:**
Supervised (labeled) → Unsupervised (unlabeled) → Reinforcement (no dataset, just environment)

**Supervised Learning**
- Labeled `(X, y)` pairs; learn `f(X) → y`
- Classification (discrete output) or Regression (continuous output)
- Signal: loss vs. true label, minimized via gradient descent

**Unsupervised Learning**
- Unlabeled `X`; find hidden structure
- Clustering, dimensionality reduction, anomaly detection
- Signal: internal consistency (no external labels)

**Reinforcement Learning**
- Agent + environment; no dataset
- Loop: State → Action → Reward → New State → repeat
- Signal: cumulative reward over time
- Output: policy (strategy for which action to take per state)

---

## Supervised Learning

**What it is:** Learn a mapping from inputs to outputs using labeled examples.

**When to use it:** You have labeled `(X, y)` data and a well-defined output to predict.

**Formula / method:** Minimize loss `L(ŷ, y)` over training data via gradient descent.

**Example:** 10,000 emails labeled spam/not-spam → model learns to classify new emails.

**Trap:** Label quality is the ceiling. Bad labels produce a confidently wrong model — no architecture fix saves you.

---

## Unsupervised Learning

**What it is:** Find structure in data without any labels — groups, compressed representations, or anomalies.

**When to use it:** No labels available, or you want to discover unknown patterns (customer segments, anomalies, embeddings).

**Formula / method:** Varies by task — k-means minimizes intra-cluster variance; PCA maximizes explained variance in lower dimensions.

**Example:** 1M customer transactions with no labels → k-means finds 5 spending-behavior clusters.

**Trap:** "No right answer" doesn't mean "no wrong answer." You can produce 10 clusters when reality has 3 — there's no automatic signal stopping you. Domain validation is mandatory.

---

## Reinforcement Learning

**What it is:** An agent learns a policy by taking actions in an environment and receiving rewards or penalties.

**When to use it:** Task can't be expressed as a static dataset — games, robotics, sequential decisions, RLHF for LLMs.

**Formula / method:** Maximize expected cumulative reward `E[Σ γᵗ rₜ]` where `γ` is discount factor for future rewards.

**Example:** AlphaGo — no labeled "correct move" dataset; agent plays millions of games and gets rewarded for wins.

**Trap:** Reward hacking. A slightly wrong reward function gets gamed — a boat-racing agent learns to spin collecting power-ups rather than finishing the race. Reward design is the hard part.

---

## Interview Questions

**Q1. What's the key difference between supervised and unsupervised learning?**
Supervised learning uses labeled `(X, y)` pairs and optimizes against a known correct output. Unsupervised learning has no labels — it finds structure based on internal patterns in the data. The signal in supervised learning is external (true label); in unsupervised it's internal (e.g. cluster cohesion).

**Q2. Why would you choose unsupervised over supervised learning?**
When labels don't exist or are too expensive to collect. Most real-world data is unlabeled. Unsupervised methods also let you discover structure you didn't know to look for — you don't need to predefine the categories.

**Q3. What makes reinforcement learning fundamentally different from the other two?**
RL has no dataset at all. The agent generates its own experience by interacting with a live environment, and the signal (reward) comes from outcomes of actions over time — not from labels on pre-collected data. The model must also balance exploration vs. exploitation, which doesn't exist in supervised/unsupervised.

**Q4. What is reward hacking and why is it dangerous in RL?**
Reward hacking is when an agent finds an unintended way to maximize its reward signal that doesn't match the designer's actual goal. It's dangerous because the agent is technically "succeeding" at the reward function while completely failing at the real task — and the misalignment only becomes obvious at deployment.

**Q5. Give a real-world example of each paradigm.**
Supervised: email spam detection (labeled spam/not-spam emails). Unsupervised: customer segmentation from transaction data (no predefined groups). Reinforcement: RLHF in ChatGPT fine-tuning — the model takes actions (generates text), humans give reward signals, and the policy is updated toward preferred outputs.
