# Leave One Out Cross-Validation and KNNs
**MALIS Project 1**

---

## Overview
This repository reproduces the results from the paper  
**“Fast Computation of Leave-One-Out Cross-Validation for k-NN Regression”**  
by **Motonobu Kanagawa**, Data Science Department, EURECOM.  
Reviewed on OpenReview: [https://openreview.net/forum?id=SBE2q9qwZj](https://openreview.net/forum?id=SBE2q9qwZj)

This implementation reproduces the main results on the **Diabetes** and **Wine** datasets from `scikit-learn`, comparing:

- **Normal/Conventional** LOOCV  
- **Fast/Proposed** LOOCV formula derived in the paper  

---

## Repository Structure

.
 ├── fast_loocv_knn.ipynb
 ├── report.pdf
 ├── README.md
 ├── fig2_diabetes.png
 ├── fig3_wine.png
 └── fig4_single_feature.png

---

## Environment Setup

### Requirements
- Python ≥ 3.9  
- Dependencies: numpy, pandas, matplotlib, scikit-learn

------

## How to Run

### 1. Run the entire experiment

```bash
python fast_loocv_knn.ipynb
```

or open it directly:

```bash
Jupyter Notebook fast_loocv_knn.ipynb
```

### 2. Expected Outputs

Running the notebook:

- Computes both **normal** and **fast** LOOCV mean squared errors (MSE) for a range of k values
- Measures execution time against sample size
- Generates and saves three figures in the working directory:

| Figure                    | Dataset                            | Description                                           |
| ------------------------- | ---------------------------------- | ----------------------------------------------------- |
| `fig2_diabetes.png`       | Diabetes                           | LOOCV scores vs k and computation time vs sample size |
| `fig3_wine.png`           | Wine                               | LOOCV scores vs k and computation time vs sample size |
| `fig4_single_feature.png` | Diabetes (BMI) / Wine (malic_acid) | Single-feature analysis                               |

------

## Code Description

### Class `FastLOOCV`

Implements both **standard** and **fast** LOOCV for k-NN regression.

| Method                  | Description                                                  |
| ----------------------- | ------------------------------------------------------------ |
| `do_normal_loocv()`     | True LOOCV using `LeaveOneOut` (re-trains the model n times) |
| `do_fast_loocv()`       | Analytical shortcut from the paper using Corollary 1, Eq. (7) |
| `fig2_diabetes()`       | Reproduces Figure 2 (Diabetes dataset)                       |
| `fig3_wine()`           | Reproduces Figure 3 (Wine dataset)                           |
| `fig4_single_feature()` | Reproduces Figure 4 (Single-feature case)                    |

Each plotting function saves a `.png` file (300 dpi) and displays the figure.

------

## AI Usage Statement

Artificial Intelligence (AI) tools (specifically ChatGPT) were used in a limited and transparent way to support, not replace, our own work.
 The AI assistance was confined to the following aspects:

1. **Language refinement and formatting** — improving readability, conciseness, and professional tone of English text in the README and report.
2. **Code robustness enhancement** — checking for potential edge cases such as invalid `k` values, numerical stability, or runtime exceptions.
3. **Documentation and presentation improvements** — structuring the README, adding markdown tables, and standardizing figure captions for academic clarity.

All core algorithmic implementation, mathematical understanding, and experimental analysis were entirely conceived, coded, and validated by us.
 We affirm that all substantive content, model design, and report writing reflect our own independent work and understanding.

------

## Reference

**Motonobu Kanagawa**,
 *Fast Computation of Leave-One-Out Cross-Validation for k-NN Regression*,
 Data Science Department, EURECOM.
 Reviewed on OpenReview: https://openreview.net/forum?id=SBE2q9qwZj

------

## Authors

- **Xiyao ZHOU** — EURECOM, MALIS 2025
- **Xuanhui YANG** — EURECOM, MALIS 2025

------

## License

This project is provided for academic and educational purposes only.