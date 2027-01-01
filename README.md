# Information Preservation and Recovery Across Spatial Resolutions in Whole-Slide Histopathology Using Foundation Models and Super-Resolution

Benchmarking state-of-the-art histopathology foundation models (**UNI2-h**, **Phikon-v2**, and **CHIEF**) alongside super-resolution (**CorPiR**) on multi-resolution Whole-Slide Images (WSIs) to evaluate cross-resolution classification of tumor and stromal regions.

*Master's Thesis Project — Quantitative and Computational Biosciences, University of Padua (2026)*

![Benchmark Overview](results/figures/Figure_2_1_Experimental_Workflow.png)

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
  * *Why?* Discriminative geometry analysis revealed that in UNI2-h and CHIEF/CTransPath, CorPiR recovered almost exclusively components **orthogonal** to the SVM decision boundary (98% of patches), whereas in Phikon-v2 it recovered the **parallel** component (64.5% of patches) that directly drives tumor vs. stroma classification.

*(See `results/figures/` and the final evaluation notebook for full plots and statistical comparisons.)*

---

## Repository Structure

```text
histopathology-fm-superres/
├── README.md
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   ├── 00_patch_selection.ipynb            # Tissue masking, HR/LR grid, cKDTree matching (14,179 pairs) & 300-patch subset
│   ├── 01_super_resolution_corpir.ipynb    # CorPiR x4 diffusion super-resolution on the 300 matched LR patches
│   └── embedding_extraction/
│       ├── 02_extract_embeddings_uni2h.ipynb   # UNI2-h (1536-dim): HR, LR, Bicubic, SR feature extraction
│       ├── 02_extract_embeddings_chief.ipynb   # CHIEF/CTransPath (768-dim): HR, LR, Bicubic, SR feature extraction
│       └── 02_extract_embeddings_phikon.ipynb  # Phikon-v2 (1024-dim): HR, LR, Bicubic, SR feature extraction
│   └── information_preservation_and_recovery/
│       ├── 03_information_preservation.ipynb   # HR vs LR 14,179 patches embeddings
│       └── 03_information_recovery.ipynb       # HR vs LR vs CorPiR SR vs Bicubic 300 patches embeddings
│   ├── 04_biological_classification.ipynb  # Linear SVMs, HoVer-Net labels, McNemar, bootstrap & geometry
│
├── data/                                   # Tracked metadata only (raw .svs & weights ignored via .gitignore)
│   └── patch_selection/
│       ├── matched_coords.csv              # 14,179 matched HR–LR coordinate pairs
│       └── sr_selection_300.csv            # 300-patch subset (seed=42)
│
└── results/                                # Optional: exported figures & summary CSVs for the README
    └── figures/
```
---

## Setup & Installation

The notebooks are designed to run on **Google Colab** (with GPU acceleration). Since each Colab session is isolated, dependencies are managed via lightweight requirements files:

```bash
git clone https://github.com/marcomasoch/histopathology-fm-superres.git
cd histopathology-fm-superres
pip install -r requirements.txt
```

> **Note:** `CHIEF/CTransPath` requires `timm==0.5.4` and `openslide` system binaries (`apt-get install -y openslide-tools`). Install `timm==0.5.4` in a separate session/environment when running `02_extract_embeddings_chief.ipynb` to avoid version conflicts with UNI2-h and Phikon-v2.

## Usage

Run the notebooks sequentially to reproduce the full benchmark:

1. **`notebooks/00_patch_selection.ipynb`** — Performs Level-3 tissue masking, builds candidate HR (Level 0) and LR (Level 1) grids, spatially matches 14,179 pairs via `cKDTree`, and samples the reproducible 300-patch subset (`seed=42`).
2. **`notebooks/01_super_resolution_corpir.ipynb`** — Generates 4× reconstructed patches (128×128) on the 300 matched LR patches using pretrained **CorPiR**.
3. **notebooks/embedding_extraction** — Extracts HR, LR, bicubic-upscaled, and CorPiR SR embeddings for each foundation model independently:
   * `02_extract_embeddings_uni2h.ipynb` (1536-dim)
   * `02_extract_embeddings_chief.ipynb` (768-dim)
   * `02_extract_embeddings_phikon.ipynb` (1024-dim)
4. **notebooks/information_preservation_and_recovery** — Cross-resolution metrics (cosine similarity, SWD, Moran's *I*, PCA).
   * `03_information_preservation.ipynb`
   * `03_information_recovery.ipynb`
6. **`notebooks/04_biological_classification.ipynb`** — HR-trained linear SVM training and testing using HoVer-Net proxy labels, discriminative geometry analysis, and final figures exported to `results/figures/`.
   
## Citation

If you find this work useful, please cite the thesis:

```bibtex
@mastersthesis{histopathology_fm_superres,
  title  = {Information Preservation and Recovery Across Spatial Resolutions in Whole-Slide Histopathology Using Foundation Models and Super-Resolution},
  author = {Marco Masoch},
  school = {University of Padua},
  year   = {2026},
  note   = {Master's Thesis in Quantitative and Computational Biosciences}
}
```
