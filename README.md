# CAWT — ECG Arrhythmia Classification

ECG arrhythmia classification project combining **Continuous Wavelet Transform (CAWT)** and deep learning models with an interactive **React + Express + SQLite** web classifier, research paper (LaTeX/Overleaf + Word), evaluation plots, and sample ECG CSV signals.

## Contents
- **ML / Training Pipeline:**
  - `CAWT_Final (1).ipynb` & `cawt_final (1).py` — Training and evaluation scripts.
  - `convert_pth_to_pt.py` & `convert_to_torchscript.py` — PyTorch model export utilities.
  - `test_prediction.py`, `verify_data.py`, `check_notebook.py`, `patch_nb.py` — Testing & data verification scripts.
- **Interactive Web Classifier (`src/`, `server.ts`, `ECGClassifier/`):**
  - **React 19**, **Vite 6**, **Tailwind CSS v4**, **Recharts**, **Framer Motion**, **Express 4**, **`better-sqlite3`**, **`@google/genai`**.
- **Research Paper & Documentation:**
  - `CAWT_ECG_Research_Paper.tex`, `CAWT_Paper_Overleaf.zip`, `ECG ARRHYTHMIA CLASSIFICATION.docx`.
  - Chapter drafts: `chapter3_ml_techniques.md`, `chapter4_deep_learning.md`, `chapter4_wavelet_section.md`, `chapter5_dataset_section.md`, `chapter5_methodology.md`, `project_report_content.md`.
- **Figures & Plots (`figs/`, `figures/`):** Confusion matrices, ROC curves, training/validation loss curves, Wavelet vs Transformer accuracy & Macro-F1 charts, and app screenshots.
- **Sample ECG Inputs (`sample_ecg_files/`):**
  - `real_Normal_N.csv`, `real_Supraventricular_S.csv`, `real_Ventricular_V.csv`, `real_Fusion_F.csv`, `real_Unknown_Q.csv`, `normal_beat.csv`, `ventricular_beat.csv`, `unknown_flat.csv`.

## How to Run the Web Classifier
1. Copy `env.example` to `.env` and set `GEMINI_API_KEY` (and `APP_URL` if deploying).
2. Install dependencies and start dev server:
   ```bash
   npm install
   npm run dev
   ```
3. Build or type-check:
   ```bash
   npm run lint
   npm run build
   npm run preview
   ```
4. Upload any CSV from `sample_ecg_files/` to test arrhythmia predictions (`N`, `S`, `V`, `F`, `Q`).