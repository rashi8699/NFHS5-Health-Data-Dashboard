# Health Insights Dashboard — NFHS-5 (India)

**Short description:** Exploratory analysis of India’s NFHS-5 dataset highlighting trends in child malnutrition, maternal health, and vaccination coverage.

## Overview
This repository contains a Jupyter Notebook that performs exploratory data analysis (EDA) on NFHS-5 state-level health indicators. The goal is to surface policy-relevant insights on child malnutrition, maternal health, vaccination coverage, and anemia prevalence across Indian states and union territories.

## Files
- `NITI Aayog Project 1.ipynb` — Main Jupyter Notebook with data cleaning, EDA, and visualizations.
- `README.md` — This file.
- `data/` — (Optional) Place your CSV datasets here. If dataset is large, consider using external storage or Git LFS.

## How to use
1. Clone or download the repository.
2. (Recommended) Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # macOS/Linux
   venv\Scripts\activate   # Windows PowerShell/CMD
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
   If you don't have `requirements.txt`, at minimum install: `pandas`, `numpy`, `matplotlib`, `seaborn`, `jupyter`.

4. Open the notebook:
   ```bash
   jupyter notebook "NITI Aayog Project 1.ipynb"
   ```

## Recommended additions
- `requirements.txt` — list of python packages used.
- `.gitignore` — ignore dataset files, `__pycache__`, and `.ipynb_checkpoints/`.
- `LICENSE` — e.g., MIT License.
- A small screenshot or GIF preview for the README to make the repo look polished.

## Notes about data
- If your dataset contains sensitive or copyrighted information, do not publish it to a public repository.
- For large datasets (>100 MB), use GitHub Releases, Git LFS, or external cloud storage (Google Drive/Dropbox) and link to it in the README.

## Author
Developed by [Your Name] — replace with your full name and contact info (email or LinkedIn).

---
**Repo short description suggestion (for GitHub "Description" field):**
Exploratory analysis of India’s NFHS-5 dataset highlighting trends in child malnutrition, maternal health, and vaccination coverage.
