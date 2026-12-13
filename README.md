# A Leakage-Controlled Temporal Evaluation of Graph-Based Fraud Detection

Code for the paper **"A Leakage-Controlled Temporal Evaluation of Graph-Based Fraud Detection: Evidence from Elliptic, Elliptic++ and AMLworld"** (under review).

We evaluate tabular, graph-neural and hybrid fraud detectors under a single **leakage-controlled temporal protocol** on three public benchmarks, and quantify how much of the usual reported performance comes from leakage, dataset artifacts, drift and label latency.

![Workflow](figures/fig_framework.png)

## Key findings

| Benchmark | Finding |
|---|---|
| **Elliptic** | A leakage-free graph score adds nothing to a random forest on all 165 features (ΔF1 = +0.000); tuned GNNs reach at most F1 = 0.55 vs 0.77 for the forest. Every static model collapses after the dark-market shutdown at step 43 (F1 ≈ 0.03). Retraining recovers post-shift F1 to 0.61 only with a one-step label delay. |
| **Elliptic++** | 27.4% of wallet rows are exact duplicates; all 55 wallet features are lifetime aggregates; the wallet label is fully determined by transaction labels. An untrained transaction-to-wallet baseline matches trained wallet models. |
| **AMLworld** | Past-only graph-pattern features raise F1 from 0.142 to 0.386 (HI-Small). A post-activity tail (59–60% laundering) inflates benchmark-split F1 by 20–35%, and whole-period aggregates inflate PR-AUC by 16–71%. 39–72% of laundering follows no labeled pattern. |

## Repository structure

```
├── notebooks/
│   ├── 01_elliptic.ipynb        # Section 4.1: baselines, GNNs, out-of-fold hybrid, drift, label delay, replication
│   ├── 02_ellipticpp.ipynb      # Section 4.2: wallet-data audit, time-respecting features, TX2W baseline, attribution
│   └── 03_amlworld.ipynb        # Section 4.3: past-only and graph-pattern features, leakage, tail, patterns, LI-Small
├── archive/
│   └── original_run.ipynb       # unmodified notebook of the original Kaggle run (all outputs)
├── scripts/
│   ├── make_framework_figure.py # Figure 1 (workflow)
│   └── make_result_figures.py   # Figures 2-6 from the recorded results
├── figures/                     # figures used in the paper (PDF and PNG)
├── requirements.txt
└── LICENSE
```

## Data

All datasets are public. Add them as inputs to a Kaggle notebook (or download them locally and edit the paths in the first code cell of each notebook).

| Dataset | Source | Used in |
|---|---|---|
| Elliptic | Kaggle: `ellipticco/elliptic-data-set` | 01, 02 |
| Elliptic++ | Google Drive linked from [git-disl/EllipticPlusPlus](https://github.com/git-disl/EllipticPlusPlus); upload the 8 CSV files as your own Kaggle dataset | 02 |
| AMLworld (IBM AML) | Kaggle: `ealtman2019/ibm-transactions-for-anti-money-laundering-aml` (only `HI-Small_*` and `LI-Small_*`) | 03 |

## How to run

1. Create a Kaggle notebook, enable a **GPU** accelerator (we used a Tesla T4), and add the datasets above as inputs.
2. Upload a notebook from `notebooks/` and set the paths in its first code cell (`E_DIR`, `EPP`, `AML`, `OUT`).
3. Run all cells. The notebooks are independent and can be run in any order.

| Notebook | Approx. runtime (T4) | Produces |
|---|---|---|
| `01_elliptic.ipynb` | 1.5–2 h | Tables 6–11, Figures 2–3 |
| `02_ellipticpp.ipynb` | 20–30 min | Tables 12–14 |
| `03_amlworld.ipynb` | ~2 h, ~13 GB RAM | Table 15, Figures 4–6 |

Figures 2–6 in the paper are drawn from the recorded results with `scripts/make_result_figures.py` (notebook 01, section 15 computes the per-step values used in Figures 2–3), and Figure 1 with `scripts/make_framework_figure.py`:

```bash
python scripts/make_framework_figure.py figures
python scripts/make_result_figures.py figures
```

## Protocol in brief

- **Temporal splits:** Elliptic steps 1–30 / 31–35 / 36–49; Elliptic++ wallets by first-appearance step; AMLworld days 1–6 / 7–8 / 9–10 with the post-activity tail held out.
- **Past-only features:** strictly earlier timestamps; no account or bank identifiers and no absolute time as features.
- **Out-of-fold graph scores:** five temporal blocks; per-step rank normalization before fusion.
- **Thresholds:** chosen on the validation period only (grid on Elliptic/Elliptic++, exact PR-curve search on AMLworld).
- **Statistics:** 5 seeds (Elliptic static) or 3 seeds; transaction-level and time-step block bootstrap (B = 1000).

## Reproducibility notes

- Seeds are fixed; GPU training of GNNs and XGBoost can still give small run-to-run differences.
- Outputs shown in `notebooks/` are taken from the original run in `archive/original_run.ipynb`; the cells marked *setup* were added so that each notebook runs on its own.
- In `03_amlworld.ipynb`, sections 4–5 print F1 values from a threshold grid that was later found to saturate at 0.95. They are kept because they define features used later, are clearly marked as superseded, and are replaced by section 6. PR-AUC values in those cells are unaffected.

## Citation

The paper is under review. Please cite the repository for now:

```bibtex
@misc{biswas2026leakage,
  title  = {A Leakage-Controlled Temporal Evaluation of Graph-Based Fraud Detection: Evidence from Elliptic, Elliptic++ and AMLworld},
  author = {Biswas, Apurbo and Momo, Morzia and Sultan, Tofayet},
  year   = {2026},
  note   = {Under review}
}
```

## License

Code is released under the MIT License. The datasets are subject to the licences of their original providers.
