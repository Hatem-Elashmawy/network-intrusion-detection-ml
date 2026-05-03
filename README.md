# Network Intrusion Detection — Multi-Class Classification of CICIDS2017

> **Multi-class machine learning pipeline classifying 2.8M network flows into 15 classes (BENIGN + 14 attack types). Built as part of the AI4 Cybersecurity course at the University of Pisa.**

![Class Distribution](figures/class_distribution.png)

---

## Highlights

- **2,830,743 network flows** classified into 15 categories: BENIGN traffic plus 14 distinct attack types (DoS, DDoS, PortScan, Heartbleed, Brute Force, XSS, SQL Injection, Bot, Infiltration, etc.).
- **Random Forest reaches 99.89% weighted F1** on the held-out test set, comparable to the dataset's reference paper (Sharafaldin et al., 2018).
- **Leak-free pipeline:** test set is touched exactly once, at the end. Cross-validation and test scores match closely — strong evidence of no overfitting.
- **Honest reporting:** per-class metrics expose model failures on the rarest classes (Heartbleed, SQL Injection, XSS) and frame them as a data limitation, not a model weakness.

> **Reproducibility note.** All numerical results in this README are reported from the committed notebook run. Re-running on different hardware or with different scikit-learn micro-versions may produce variations of ±0.05 percentage points in weighted F1 due to non-determinism in tree-based models.

---

## Methodology

The project follows a standard 7-stage ML pipeline (acquisition → exploration → preprocessing → processing → evaluation → reporting), with cybersecurity-specific design choices at each step.

### 1. Data Acquisition

The CICIDS2017 dataset (Canadian Institute for Cybersecurity, University of New Brunswick) consists of 8 CSV files covering 5 days of network traffic captured on a real testbed in July 2017. Each row represents a network flow — a sequence of packets sharing the same 5-tuple (src IP, dst IP, src port, dst port, protocol) — summarized into 79 statistical features by CICFlowMeter.

### 2. Data Exploration

![Class imbalance](figures/class_distribution.png)

The dataset has extreme class imbalance: BENIGN is 80.3% of all rows (2.27M), while Heartbleed has only 11 rows. The 200,000:1 ratio between majority and minority classes drives many downstream design decisions.

### 3. Preprocessing

| Step | What I did | Why |
|------|------------|-----|
| Label encoding fix | Replace U+FFFD → U+2013 in label column | A character encoding bug in the published CSVs would silently turn 2,180 Web Attack rows into NaN |
| Missing value handling | Inf → NaN, negative time → NaN, drop duplicate column | Point-wise integrity fixes; safe to do before split |
| Outlier analysis | IQR method per class — kept all rows | Attack classes have 97-100% outlier rate. **In intrusion detection, attacks ARE the anomalies** — removing them would delete the signal |
| Feature selection | Variance threshold + correlation filter + mutual information | Reduces 77 features → 52 (32% reduction). Done on training data only |
| Normalization | StandardScaler on numeric features (inside Pipeline) | Required for KNN and Logistic Regression. Skipped for port and flag count features (categorical-like) |
| Rebalancing | `class_weight='balanced'` (rejected SMOTE) | Avoids generating synthetic network flows that may be physically invalid |

![Per-class outlier rate — attack traffic IS the outlier](figures/outlier_by_class.png)

### 4. Models Compared

Four classifiers spanning different families:

| Model | Family | Class weight | CV F1 |
|-------|--------|--------------|-------|
| KNN (k=5) | Instance-based | Not supported | 0.9876 |
| Logistic Regression | Linear | balanced | 0.3486 |
| Decision Tree | Non-linear, interpretable | balanced | 0.9985 |
| Random Forest (200 trees) | Ensemble | balanced | 0.9985 |

LR's poor performance is a useful diagnostic — it confirms the problem is non-linear.

![Model comparison](figures/model_comparison_cv.png)

### 5. Evaluation

- **5-fold Stratified Cross-Validation** with weighted metrics (accuracy, precision, recall, F1).
- **Paired t-test with Bonferroni correction** for statistical model comparison: 6 pairwise comparisons → corrected α = 0.0083. Result: KNN, DT, RF all significantly different from LR; **DT and RF are statistically tied (p = 0.518)**.
- **One-vs-Rest ROC curves** for KNN, DT, RF (LR excluded due to unreliable predict_proba).
- **Per-class metrics** to expose rare-class failures hidden by aggregate scores.

![Per-class recall heatmap](figures/per_class_recall_heatmap.png)

### 6. Honest Limitations

The 99.89% headline number hides three rare-class failures:

| Class | Test Samples | F1 |
|-------|--------------|-----|
| Heartbleed | 2 | 0.000 |
| SQL Injection | 4 | 0.000 |
| Web Attack — XSS | 130 | 0.342 |

**This is a data limitation, not a model failure.** With only 9 training samples of Heartbleed, no algorithm can reliably learn the class. The fix requires either more data (not available in CICIDS2017) or combining ML with signature-based detection at the packet-payload level.

Other limitations to be aware of:

- **Random split, not temporal split.** Flows are shuffled across the full 5-day capture; a deployed IDS would only see past traffic. This overstates real-world performance.
- **No hyperparameter tuning.** Defaults are used for all models. A GridSearchCV pass might shift results slightly, but is unlikely to change the DT/RF tie.

---

## Repository Structure

```
.
├── README.md
├── LICENSE
├── requirements.txt
├── notebooks/
│   └── intrusion_detection.ipynb       # main analysis notebook
├── figures/                            # all generated plots (13 PNGs)
├── docs/
│   └── presentation.pdf                # course presentation slides
└── data/                               # not committed — see data/README.md
    └── README.md
```

---

## Reproducing the Results

### Prerequisites
- Python 3.10 or newer
- About 8 GB RAM (the dataset is 2.8M rows)

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/Hatem-Elashmawy/network-intrusion-detection-ml.git
   cd network-intrusion-detection-ml
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Get the dataset**
   See `data/README.md` for instructions to download the 8 CICIDS2017 CSVs and merge them into `data/merged_dataset.csv`.

4. **Run the notebook**
   ```bash
   jupyter notebook notebooks/intrusion_detection.ipynb
   ```

---

## Tech Stack

- **Python** 3.10+
- **scikit-learn** — Pipeline, ColumnTransformer, models, metrics
- **pandas / NumPy** — data handling
- **matplotlib / seaborn** — visualization
- **SciPy** — paired t-test for model comparison

---

## References

1. Sharafaldin, I., Lashkari, A. H., & Ghorbani, A. A. (2018). *Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization.* ICISSP 2018.
2. Canadian Institute for Cybersecurity, University of New Brunswick. *CICIDS2017 Dataset.* https://www.unb.ca/cic/datasets/ids-2017.html
3. CICFlowMeter — feature extraction tool from raw pcap files.

---

## License

MIT — see `LICENSE` file.

---

## Acknowledgements

This project was developed as coursework for the AI4 Cybersecurity course at the University of Pisa, taught by Prof. Francesco Marcelloni and Prof. Fabrizio Ruffini.
