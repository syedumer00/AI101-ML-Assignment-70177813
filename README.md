# AI-101 Machine Learning Assignment — A1, B1 and C1

**University:** The University of Lahore — Department of Intelligent Systems  
**Student:** Syed Muhammad Umer  
**Roll number:** 70177813  
**Section:** C

## Selected graded tasks
- **Pool A — A1:** Breast Cancer Diagnosis from Cell-Nucleus Measurements
- **Pool B — B1:** Detecting Fraudulent Job Postings
- **Pool C — C1:** English-to-Urdu Neural Machine Translation

## Repository layout
Each task folder contains its notebook, dataset instructions, figures and IEEE two-column report source/PDF. Notebooks must be executed from top to bottom before submission. No metric or report result should be entered until it has been produced by the notebook.

## Setup
Use Python 3.11. Install dependencies:

```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

## Datasets
- **A1:** Loaded using `sklearn.datasets.load_breast_cancer`.
- **B1:** Download [Real or Fake Job Posting Prediction](https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction). Place `fake_job_postings.csv` in `B1_Fake_Job_Postings/data/`.
- **C1:** OPUS-100 English–Urdu (Hugging Face config `en-ur`); pretrained comparison model: `Helsinki-NLP/opus-mt-en-ur`.

## Compute
A1 can run on CPU. B1 may require substantial memory for TF-IDF. C1 should be run in Google Colab or Kaggle with a GPU where available. Save executed notebooks and generated figures.

## Reproducibility and integrity
Random seed: **42**. Fit preprocessing only on training data; tune on validation/CV data and use the test set only for final evaluation. Do not commit datasets or model checkpoints larger than 50 MB. Cite datasets and libraries. Review and understand all AI-assisted code before submission and be prepared to explain it in a viva.

## Status
This is a working project scaffold. Results, figures and reports are pending successful notebook execution and verification. See `AI_DISCLOSURE.md`.
