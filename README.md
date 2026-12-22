# Histopathology Foundation Models & Super-Resolution Benchmark

Benchmarking state-of-the-art histopathology foundation models (**UNI2-h**, **Phikon-v2**, and **CHIEF**) alongside super-resolution (**CorPiR**) on multi-resolution Whole-Slide Images (WSIs) to evaluate cross-resolution classification of tumor and stromal regions.

*Master's Thesis Project — Quantitative and Computational Biosciences, University of Padua (2026)*

![Benchmark Overview](assets/benchmark_overview.png)
> *Placeholder: Replace with your main summary figure exported from the final plotting notebook.*

---

## Project Overview

Whole-Slide Images (WSIs) captured at lower magnifications reduce storage and computational overhead, but often degrade downstream representation quality. This repository implements an end-to-end pipeline to evaluate:

1. **Cross-resolution robustness** of embeddings extracted by three major computational pathology foundation models: **UNI2-h**, **Phikon-v2**, and **CHIEF/CTransPath**.
2. **Impact of super-resolution (CorPiR)** on restoring high-resolution visual features compared to bicubic interpolation.
3. **Downstream classification performance** comparing tumor vs. stromal tissue discrimination (linear SVM trained on spatially separated HR patches and evaluated on HoVer-Net–derived proxy labels).

---

## Key Findings

* **Best cross-resolution stability (embedding space):** Across 14,179 spatially aligned HR–LR patch pairs, **UNI2-h** achieved the strongest separation between matched and random pairs (`0.207` cosine similarity margin) and the lowest Sliced Wasserstein Distance (SWD), while **CHIEF/CTransPath** showed the highest absolute similarity (`0.814`, though with a higher random baseline of `0.685`).
* **Super-resolution impact (CorPiR):** CorPiR significantly improved paired HR–LR cosine similarity for **UNI2-h** (`+0.1003`, 89.0% of patches improved) and **CHIEF/CTransPath** (`+0.0818`, 99.7% improved), while showing no paired gain for **Phikon-v2** (`-0.0084`, 43.0% improved)—even though SWD decreased for all three models.
* **Downstream classification & discriminative geometry:** Surprisingly, linear SVM accuracy showed the opposite trend on the 152-patch test set:
  * **Phikon-v2:** HR `98.68%` → LR `71.05%` → Bicubic `78.29%` → SR `89.47%` (`+18.42 pp` vs LR, *p* < 0.001).
  * **UNI2-h:** HR `100.00%` → LR `82.89%` → Bicubic `81.58%` → SR `81.58%` (no benefit from SR).
  * **CHIEF/CTransPath:** HR `99.34%` → LR `96.71%` → Bicubic `98.03%` → SR `91.45%` (*p* = 0.0215 vs LR).
  * *Why?* Discriminative geometry analysis revealed that in UNI2-h and CHIEF/CTransPath, CorPiR recovered almost exclusively components **orthogonal** to the SVM decision boundary (>97% of patches), whereas in Phikon-v2 it recovered the **parallel** component (65.79% of patches) that directly drives tumor vs. stroma classification.

*(See `assets/` and the final evaluation notebook for full plots and statistical comparisons.)*

---

## Repository Structure

```text
histopathology-fm-superres/
├── README.md
├── requirements.txt                         # Common dependencies (UNI2-h, Phikon-v2, analysis & plots)
├── requirements_chief.txt                   # Isolated dependencies for CHIEF (timm==0.5.4)
├── assets/                                  # Final thesis figures exported for the README
│   └── benchmark_overview.png
└── notebooks/
    ├── 01_patch_extraction_and_qc.ipynb     # (Optional) HR/LR patch extraction from WSI
    ├── 02_super_resolution_corpir.ipynb     # 4× super-resolution (CorPiR) and bicubic baseline
    ├── embedding_extraction/
    │   ├── uni2h_embedding_extraction.ipynb
    │   ├── phikon_v2_embedding_extraction.ipynb
    │   └── chief_embedding_extraction.ipynb
    ├── 03_evaluation_and_svm.ipynb          # Cosine similarity, SWD, Moran's I, SVM, discriminative geometry
    └── 04_thesis_plots.ipynb                # Clean generation of final thesis and README figures
```
---

## Setup & Installation

The notebooks are designed to run on **Google Colab** (with GPU acceleration). Since each Colab session is isolated, dependencies are managed via lightweight requirements files:

    git clone https://github.com/marcomasoch/histopathology-fm-superres.git
    cd histopathology-fm-superres
    pip install -r requirements.txt

> **Note:** `CHIEF/CTransPath` requires `timm==0.5.4` and `openslide` system binaries (`apt-get install -y openslide-tools`). Use `requirements_chief.txt` (or a separate conda/virtual environment) when running `chief_embedding_extraction.ipynb` to avoid version conflicts with UNI2-h and Phikon-v2.

---

## Usage

Run the notebooks sequentially to reproduce the full benchmark:

1. **`01_patch_extraction_and_qc.ipynb`** *(optional)* — Extracts spatially aligned HR/LR patch pairs from the TCGA-OV WSI and runs basic quality control.
2. **`02_super_resolution_corpir.ipynb`** — Generates 4× reconstructed patches using **CorPiR** and bicubic interpolation.
3. **`embedding_extraction/`** — Extracts HR, LR, bicubic, and SR embeddings for each foundation model independently:
   * `uni2h_embedding_extraction.ipynb`
   * `phikon_v2_embedding_extraction.ipynb`
   * `chief_embedding_extraction.ipynb`
4. **`03_evaluation_and_svm.ipynb`** — Computes cross-resolution metrics (cosine similarity, SWD, Moran's *I*), trains/evaluates the linear SVM classifiers, and performs the discriminative geometry analysis.
5. **`04_thesis_plots.ipynb`** — Generates and exports the final figures saved in `assets/`.

---

## Citation

If you find this work useful, please cite the thesis:

    @mastersthesis{histopath_fm_superres_2026,
      title  = {Information Preservation and Recovery Across Spatial Resolutions in Whole-Slide Histopathology Using Foundation Models and Super-Resolution},
      author = {Marco Masoch},
      school = {University of Padua},
      year   = {2026},
      note   = {Master's Thesis in Quantitative and Computational Biosciences}
    }
