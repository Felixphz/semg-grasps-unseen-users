# Subject information and functional grasp recognition in sEMG representations for unseen users

Code and results of a study that compares a 1D convolutional network with six classic-feature baselines for recognizing the **23 functional grasps of NinaPro DB2 (Exercise C)** in people who did not take part in training. Everything is evaluated with **leave-one-subject-out (LOSO) validation** over the 40 subjects.

The question is not only how well the grasp is recognized in a new user. We also measure **how much information about the person the representation keeps**, and how much of the accuracy reached within each person is preserved when moving to another person.

> Undergraduate project, Universidad de Antioquia (Medellín, Colombia).

---

## Main results

| Measure (40 subjects, LOSO) | Network (encoder) | Classic features |
|---|---|---|
| Cross-subject kNN accuracy, per 200 ms window | **24.0 %** | 18.4 % (best baseline, B4) |
| kNN accuracy, smoothed window (N = 12) | **37.0 %** | 23.9 % (B3) |
| kNN accuracy, per repetition | **46.1 %** | 29.8 % (B3) |
| Same linear classifier (LDA) on both | 25.9 % | 23.2 % (B4) |
| Subject-identity probe (chance: 2.6 %) | **27.5 %** | 80.3 % (unprojected); 46–50 % (LDA projection) |
| Within-subject kNN accuracy | 48.6 % | **63.0 %** |

Chance for 23 grasps is 4.3 %.

- The network beats the best baseline by 5.6 points (95 % CI: 4.6–6.7; 39 of 40 subjects). With the same linear classifier on both representations, the difference drops to 2.7 points. A good part of the advantage comes from multi-subject supervision.
- The advantage holds in the 30 subjects that did not take part in model selection.
- The network carries much less subject information than the features, but it is **not invariant**: the probe stays about ten times above chance. It also separates grasps worse within each person.
- In the ablation on 10 subjects, cross-entropy outperformed a supervised contrastive loss (SupCon) whose positives are the same grasp performed by another subject. The components designed for invariance (cross-subject positives, per-subject batches, EA) reduced subject information without changing accuracy.
- The confusions that recur across subjects occur between grasps with similar postures. The classic features largely confuse the same pairs.

---

## Repository structure

```
.
├── README.md
├── requirements.txt
├── notebooks/                     Pipeline of the paper, in execution order
│   ├── 00-final-model-cross-entropy.ipynb
│   ├── 01-baselines.ipynb
│   ├── 02-ablations.ipynb
│   ├── 03-shuffle-test.ipynb
│   ├── 04-subject-information-and-confusions.ipynb
│   └── previous/                  Earlier versions (without outputs), for reference
│       ├── 05-cross-subject-supcon.ipynb
│       ├── 06-new-database-test.ipynb
│       └── 07-per-subject-validation.ipynb
└── results/
    └── ablations/                 LOSO metrics of each variant (config.json + CSV)
```

The main notebooks are kept **with their outputs**, so they can be read on GitHub without running them again. The saved outputs are from the original run and are still in Spanish; they will be in English once the notebooks are re-run.

Column names, CSV files and output folders keep their original Spanish names (e.g. `sujeto`, `nivel`, `lineas_base_por_sujeto.csv`), because the code and the files in `results/` use them.

---

## Data

The data are **not included in the repository**. They must be downloaded from the official NinaPro website: <https://ninapro.hevs.ch/>. Their use is subject to the conditions of that website.

- Database: **NinaPro DB2**, 40 able-bodied subjects, files `S<n>_E2_A1.mat`. In DB2, Exercise C is in `E2`.
- We use the 8 ring electrodes, the `emg` signal, the `restimulus` labels (grasps with ID 18–40) and `rerepetition`.
- The notebooks search for the `.mat` files recursively under `DATA_DIR`. Change that variable in the configuration cell if you are not running on Kaggle.

> The code can merge other databases (DB1, DB4, DB5, DB7) through the `DATABASES` variable, but the paper uses DB2 only.

---

## Pipeline

| Step | Detail |
|---|---|
| Filtering and resampling | 4th-order Butterworth band-pass and anti-aliasing resampling (`resample_poly`) |
| Segmentation | 200 ms windows with a 100 ms step, within each repetition |
| Activity gate | Envelope normalized by the subject's rest; threshold = median + 2·MAD of the rest. Keeps 185,834 of 227,325 windows |
| Normalization | Per-subject z-score and Euclidean alignment (EA, shrinkage 0.1). The statistics of the test subject are estimated **without labels** on its own session (transductive) |
| Encoder | 1D CNN (291,584 parameters) → 128-dimensional embedding, with a linear 23-class head and cross-entropy |
| Training | Per-subject batches (8 subjects × 23 grasps × 4 windows = 736), augmentation before EA, AdamW (lr 10⁻³, weight decay 10⁻⁴), cosine decay, 125 epochs × 100 steps, seed 42 |
| Evaluation | 40-fold LOSO: cosine kNN (k = 15 for windows, k = 5 for repetitions), centroid, margin, ARI, subject probe, invariance index, RSA, transfer ratio and confusion pairs |
| Statistics | Bootstrap over subjects (10,000 resamples, 95 % CI), Wilcoxon, Holm correction, rank-biserial r |

### Baselines

| ID | Representation |
|---|---|
| B0 | 64 features (8 per channel), Yeo-Johnson + per-subject z-score, Euclidean distance |
| B1 | B0 with cosine distance |
| B2 | B0 computed after EA |
| B3 | B2 + LDA (22 dimensions) |
| B4 | Hudgins features + VAR + MNF (48), after EA, + LDA |
| B5 | Riemannian tangent space with per-subject recentering + LDA |

---

## How to reproduce

The notebooks were written for **Kaggle**. The default paths point to `/kaggle/input/...` and are changed in the first configuration cell of each notebook.

| Order | Notebook | What it does | GPU | Input | Output |
|---|---|---|---|---|---|
| 00 | `00-final-model-cross-entropy` | Trains the encoder on the 40 LOSO folds, computes the metrics and saves the embeddings | Yes (tested with 2 × T4) | DB2 `.mat` files | `fold_S*.npz`, `loso_metrics.csv`, figures, `final/` |
| 01 | `01-baselines` | Computes B0–B5, compares them with the encoder, and runs the probe on LDA and the check on the 30 subjects that were not in the ablation | No | `.mat` + folder with the `fold_S*.npz` from notebook 00 (`MODEL_DIR_NAME`) | `outputs/15_lineas_base_ce` |
| 02 | `02-ablations` | One run per variant (`ABLATION = "A0b"`, `"A1"`, `"A2b"`, …) on 10 fixed subjects (S2, S6, …, S38) | Yes | `.mat` | `outputs/16_ablacion_<ID>` |
| 03 | `03-shuffle-test` | Combining contiguous vs. non-contiguous windows | No | `fold_S*.npz` from notebook 00 | `prueba_barajado/` |
| 04 | `04-subject-information-and-confusions` | Invariance index, RSA, within vs. cross-subject, confusions, dendrogram and Feix categories | No | `fold_S*.npz` from notebook 00 | figures and CSV |

Some output folders keep prefixes from an earlier numbering (`11b_db2_…`, `outputs/15_lineas_base_ce`, `outputs/16_ablacion_<ID>`). There is no need to rename them: the notebooks look them up by those names.

`RESUME_LOSO = True` reuses the folds that are already finished. If Kaggle ends the session, re-running continues where it left off.

### About the ablations

`results/ablations/` contains the output of each run, and its `config.json` states exactly what was changed.

- **Single-factor variants on A0b**: `A0b` (SupCon reference), `A1`, `A2b`, `A3b` and `A4b`. These are the ones reported as such in the paper.
- **Cumulative sequence**: `A2`, `A3`, `A4`, `A5` and `A6` carried over changes from earlier runs, because they were run in the same kernel before the notebook was fixed. That is why they are not single-factor. The paper reports `A4`, `A5` and `A6` only as a cumulative sequence; `A2` and `A3` are not used.
- The `02-ablations.ipynb` notebook in the repository already includes the fix: it restores the base configuration before each run and checks that the data are the same.

### Local environment

```bash
python -m venv .venv
source .venv/bin/activate          # on Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

---

## Citation

If you use this code, please cite the paper (reference to be completed upon publication) and the database:

> Atzori, M., Gijsberts, A., Castellini, C., Caputo, B., Hager, A.-G. M., Elsig, S., Giatsidis, G., Bassetto, F., & Müller, H. (2014). Electromyography data for non-invasive naturally-controlled robotic hand prostheses. *Scientific Data, 1*, 140053. https://doi.org/10.1038/sdata.2014.53

## Acknowledgments

Intelligent Information Systems Laboratory (In2Lab) and Bioinstrumentation and Clinical Engineering Research Group (GIBIC), Universidad de Antioquia.
