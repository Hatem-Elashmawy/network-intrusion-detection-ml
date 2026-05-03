# Dataset Setup

The CICIDS2017 dataset is too large to commit to GitHub (~500 MB), and the Canadian Institute for Cybersecurity has redistribution restrictions. Follow these steps to get and prepare the data.

## 1. Download the dataset

Visit the official source:

**https://www.unb.ca/cic/datasets/ids-2017.html**

Fill in the form (free academic use) and download `MachineLearningCSV.zip`. Extract it. You should have **8 CSV files**:

| File | Day | Attacks |
|------|-----|---------|
| `Monday-WorkingHours.pcap_ISCX.csv` | Mon | BENIGN only |
| `Tuesday-WorkingHours.pcap_ISCX.csv` | Tue | FTP-Patator, SSH-Patator |
| `Wednesday-workingHours.pcap_ISCX.csv` | Wed | DoS Hulk/GoldenEye/slowloris/Slowhttptest, Heartbleed |
| `Thursday-WorkingHours-Morning-WebAttacks.pcap_ISCX.csv` | Thu AM | Web Attacks (Brute Force, XSS, SQL Injection) |
| `Thursday-WorkingHours-Afternoon-Infilteration.pcap_ISCX.csv` | Thu PM | Infiltration |
| `Friday-WorkingHours-Morning.pcap_ISCX.csv` | Fri AM | Bot |
| `Friday-WorkingHours-Afternoon-PortScan.pcap_ISCX.csv` | Fri PM #1 | PortScan |
| `Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv` | Fri PM #2 | DDoS |

Place all 8 files in this `data/` directory.

## 2. Merge them into one CSV

The notebook expects a single file called `merged_dataset.csv`. Merge the 8 files using `pd.concat`:

```python
import pandas as pd
import glob

files = sorted(glob.glob("data/*WorkingHours*.csv"))
dfs = [pd.read_csv(f) for f in files]
merged = pd.concat(dfs, axis=0, ignore_index=True)
merged.to_csv("data/merged_dataset.csv", index=False)

print(f"Merged: {len(merged):,} rows × {merged.shape[1]} columns")
# Should print: Merged: 2,830,743 rows × 79 columns (or 80 with the duplicate Fwd Header Length)
```

After merging, you can delete the 8 individual CSVs to save space (the notebook only needs `merged_dataset.csv`).

## 3. Verify

The merged file should have:
- **2,830,743 rows**
- **79 numeric features + 1 label column**
- **15 unique class labels** in the `Label` column (BENIGN + 14 attack types)
