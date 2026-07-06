# CLAHE + Krill Herd Optimization for Medical Image Contrast Enhancement

## Overview

This project implements an optimized Contrast Limited Adaptive Histogram Equalization (CLAHE) algorithm using the Krill Herd (KH) optimization algorithm for automatic parameter tuning. The objective is to enhance the contrast of grayscale medical images while preserving structural details and avoiding excessive noise amplification.

The KH algorithm searches for the optimal CLAHE parameters by maximizing multiple image quality measures.

---

## Features

- Automatic optimization of CLAHE parameters
- Krill Herd (KH) based metaheuristic optimization
- Medical image enhancement
- Multi-objective fitness evaluation
- Performance comparison with conventional CLAHE
- Evaluation using standard image quality metrics

---

## Optimization Parameters

The Krill Herd algorithm optimizes:

| Parameter | Range |
|-----------|-------|
| Clip Limit | 0.01 – 0.1 |
| Tile Grid Size | 2 × 2 – 16 × 16 |

---

## Objective Function

The optimization attempts to maximize image quality using a weighted fitness function:

Fitness = w1 × Contrast + w2 × Entropy + w3 × Sharpness

where

- Contrast → Standard deviation
- Entropy → Information content
- Sharpness → Variance of Laplacian (or Gradient Energy)

---

## Folder Structure

```
Project/
│
├── Images/
│   ├── CT/
│   ├── MRI/
│   └── Xray/
│
├── Results/
│   ├── Enhanced/
│   ├── Metrics/
│   └── Plots/
│
├── KH_CLAHE.py
├── kh_algorithm.py
├── objective_function.py
├── metrics.py
├── utils.py
└── README.md
```

---

## Requirements

Python 3.10+

Required packages

```
numpy
opencv-python
scipy
matplotlib
scikit-image
pandas
```

Install using

```bash
pip install -r requirements.txt
```

or

```bash
pip install numpy opencv-python scipy matplotlib scikit-image pandas
```

---

## Input

- Grayscale medical image
- PNG
- JPG
- BMP
- TIFF

Example:

```
Images/CT/brain_ct.png
```

---

## Output

The program generates

- Enhanced image
- Optimized Clip Limit
- Optimized Tile Grid Size
- Image quality metrics
- Fitness convergence graph

Example output

```
Results/
│
├── Enhanced/
│      brain_ct_KH.png
│
├── Metrics/
│      metrics.csv
│
└── Plots/
       convergence.png
```

---

## Image Quality Metrics

The following metrics are computed.

- Entropy
- PSNR
- SSIM
- AMBE
- CII
- EPI
- Sharpness
- Standard Deviation
- MSE
- RMSE

---

## Krill Herd Parameters

Typical settings

| Parameter | Value |
|-----------|-------|
| Population Size | 30 |
| Maximum Iterations | 100 |
| Inertia Weight | 0.5 |
| Foraging Motion | Enabled |
| Diffusion Motion | Enabled |
| Maximum Speed | 0.02 |

These parameters can be modified in the KH configuration section.

---

## Algorithm Workflow

1. Read medical image
2. Initialize Krill Herd population
3. Generate random CLAHE parameters
4. Apply CLAHE
5. Compute image quality metrics
6. Calculate fitness
7. Update krill positions
8. Repeat until maximum iterations
9. Obtain best CLAHE parameters
10. Generate enhanced image
11. Save results

---

## Running the Program

```bash
python KH_CLAHE.py
```

or

```bash
python main.py
```

---

## Example Results

| Image | Original | KH Optimized CLAHE |
|--------|----------|-------------------|
| CT | Low Contrast | Enhanced Contrast |
| MRI | Low Visibility | Improved Tissue Detail |
| X-ray | Poor Bone Contrast | Clear Bone Structures |

---

## Applications

- CT image enhancement
- MRI enhancement
- Chest X-ray enhancement
- Ultrasound preprocessing
- Medical image analysis
- Computer-aided diagnosis (CAD)

---

## Citation

If you use this code in your research, please cite:

S. Manna et al.,
"Krill Herd Optimization-Based Contrast Limited Adaptive Histogram Equalization for Medical Image Enhancement."

(Add journal/conference details after publication.)

---

## Future Work

- Multi-objective KH optimization
- Color medical image enhancement
- Deep learning assisted optimization
- Hybrid KH + NSGA-II optimization
- GPU implementation
- Real-time enhancement

---

## License

This project is intended for academic and research purposes.

---

Research Area:
- Medical Image Processing
- Bio-signal Processing
- Image Enhancement
- Evolutionary Optimization
- Artificial Intelligence
