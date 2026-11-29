# AI-101 ML Assignment — Training ML Models on Three Data Modalities

| Name | Roll No. | Section | Instructor |
|---|---|---|---|
| Zaid Masood | 70174206 | A | Dr. Muhammad Awais |

## Tasks

**Graded tasks (one per pool): A1, B1, C3.**

Additional completed tasks: A2, A3, B2, B3, C1. Task C2 (XSum summarisation) was not attempted
because no GPU runtime was available, so this submission has 8 of the 9 tasks.

| Pool | Task | Notebook | Report |
|---|---|---|---|
| A — Numerical | A1 Breast Cancer Diagnosis | [A1_notebook.ipynb](A1_Breast_Cancer/A1_notebook.ipynb) | [70174206_A1_Report.pdf](A1_Breast_Cancer/report/70174206_A1_Report.pdf) |
| A — Numerical | A2 Concrete Compressive Strength | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70174206_A2_Report.pdf](A2_Concrete_Strength/report/70174206_A2_Report.pdf) |
| A — Numerical | A3 Dry Bean Variety Recognition | [A3_notebook.ipynb](A3_Dry_Bean/A3_notebook.ipynb) | [70174206_A3_Report.pdf](A3_Dry_Bean/report/70174206_A3_Report.pdf) |
| B — Numerical + Text | B1 Fake Job Postings | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70174206_B1_Report.pdf](B1_Fake_Job_Postings/report/70174206_B1_Report.pdf) |
| B — Numerical + Text | B2 Wine Review Scores | [B2_notebook.ipynb](B2_Wine_Reviews/B2_notebook.ipynb) | [70174206_B2_Report.pdf](B2_Wine_Reviews/report/70174206_B2_Report.pdf) |
| B — Numerical + Text | B3 Clothing Review Ratings | [B3_notebook.ipynb](B3_Clothing_Reviews/B3_notebook.ipynb) | [70174206_B3_Report.pdf](B3_Clothing_Reviews/report/70174206_B3_Report.pdf) |
| C — Sequence-to-sequence | C1 English→Urdu NMT (run on Colab T4; metrics recomputed in `C1_part2_from_saved_outputs.ipynb`) | [C1_notebook.ipynb](C1_English_Urdu_NMT/C1_notebook.ipynb) | [70174206_C1_Report.pdf](C1_English_Urdu_NMT/report/70174206_C1_Report.pdf) (per-filter counts: `C1_cleaning_counts.ipynb`) |
| C — Sequence-to-sequence | C3 Image Captioning | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [70174206_C3_Report.pdf](C3_Image_Captioning/report/70174206_C3_Report.pdf) |

## Headline results (test set; all numbers come from the executed notebooks)

| Task | Selected model (chosen on CV / validation) | Primary metrics |
|---|---|---|
| A1 | RBF-SVM (C = 10, γ = 0.01, balanced) | Recall 0.9524, F1 0.9756, ROC-AUC 0.9970; recall 0.9762 at threshold 0.302 |
| A2 | Gradient Boosting + engineered w/c ratio and log(age) | RMSE 4.256 MPa, MAE 2.813 MPa, R² 0.939 |
| A3 | RBF-SVM (C = 100, γ = 0.01, balanced) | Macro-F1 0.9329, accuracy 0.9213 |
| B1 | LightGBM, TF-IDF + structured features | Fraud F1 0.8409, PR-AUC 0.9385, ROC-AUC 0.9944 |
| B2 | LightGBM, TF-IDF + metadata | MAE 1.1132, RMSE 1.4241, R² 0.7879 |
| B3 | LightGBM (balanced), TF-IDF + structured | Macro-F1 0.4591, ordinal MAE 0.4685; 3-class macro-F1 0.6404 |
| C1 | GRU + Bahdanau attention (beam k = 4) vs MarianMT | BLEU 6.34 / chrF 22.62 vs 25.67 / 46.35 (MarianMT reproduces 11.15 % of references exactly) |
| C3 | ResNet-50 + attention LSTM, beam k = 5 | BLEU-1 0.6205, BLEU-4 0.2199 (merge model: 0.5772 / 0.1843) |

## Repository layout

```
AI101-ML-Assignment-70174206/
|-- README.md  AI_DISCLOSURE.md  requirements.txt  .gitignore
|-- A1_Breast_Cancer/      A1_notebook.ipynb, results_A1.json, figures/, report/(pdf + source/), data/README.md
|-- A2_Concrete_Strength/  A2_notebook.ipynb, results_A2.json, figures/, report/(pdf + source/), data/README.md
|-- A3_Dry_Bean/           A3_notebook.ipynb, results_A3.json, validation_search_log.csv, figures/, report/, data/README.md
|-- B1_Fake_Job_Postings/  B1_notebook.ipynb, results_B1.json, figures/, report/, data/README.md
|-- B2_Wine_Reviews/       B2_notebook.ipynb, results_B2.json, figures/, report/, data/README.md
|-- B3_Clothing_Reviews/   B3_notebook.ipynb, results_B3.json, figures/, report/, data/README.md
|-- C1_English_Urdu_NMT/   C1_notebook.ipynb (Colab), C1_part2_from_saved_outputs.ipynb, C1_cleaning_counts.ipynb, C1_outputs/, report/, data/README.md
`-- C3_Image_Captioning/   C3_notebook.ipynb, results_C3.json, figures/, report/, data/README.md, weights/README.md
```

## How to run

```bash
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
# get the data as described in each task's data/README.md (A1 needs nothing)
cd A2_Concrete_Strength && jupyter nbconvert --to notebook --execute --inplace A2_notebook.ipynb
```

Each notebook runs top to bottom on a CPU (2 cores: A1 ≈ 2 min, A2 ≈ 6 min, A3 ≈ 3 min, B1 ≈ 15 min, B2 ≈ 45 min,
B3 ≈ 30 min, C3 ≈ 60 min; most of the B time is LightGBM — a Colab/Kaggle runtime is faster). C3 was trained on the CPU
(Intel Xeon @ 2.10 GHz, 2 threads, no GPU): feature extraction 7.7 min, Model 1 6.5 min, Model 2 41.2 min, uses random seed 42 and writes
its figures to `figures/` and its numbers to `results_<task>.json`. Reports are compiled from `report/source/*.tex`
with `pdflatex` (C1 with `xelatex`, for the Urdu font; Overleaf works too); figure paths are relative (`../../figures/`).

Hardware used for the saved outputs: 2-core x86-64 CPU, 8 GB RAM, no GPU.
