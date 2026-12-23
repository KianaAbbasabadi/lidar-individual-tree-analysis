<div align="center">

# 🌲 LiDAR Individual Tree Analysis

**Estimating height, crown, stem and volume metrics of individual trees from LiDAR point clouds**

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-F37626?logo=jupyter&logoColor=white)](notebooks/tree_parameter_analysis.ipynb)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

<img src="results/figures/height_map.png" width="600" alt="Height map of the three analysed trees">

</div>

## Overview

This project takes a ground point cloud and three pre-segmented tree point clouds (PLY) and derives the main structural parameters of each tree:

- 📏 Total height, crown base height and crown width
- ⭕ Diameter at breast height, using least-squares circle fitting
- 🧊 Crown volume (voxel occupancy) and bole volume (stacked cylinders)
- 🔍 Sensitivity of crown volume to voxel size
- 📊 Annotated tree diagrams, comparison charts and a height map

## Results

| Tree | TH (m) | CW (m) | DBH (m) | CBH (m) | CV (m³) | BCV (m³) |
|:----:|-------:|-------:|--------:|--------:|--------:|---------:|
| 1 | 7.03 | 2.06 | 0.089 | 2.25 | 2.26 | 0.014 |
| 2 | 13.88 | 2.84 | 0.201 | 3.50 | 8.23 | 0.104 |
| 3 | 7.02 | 1.55 | 0.092 | 2.00 | 2.33 | 0.015 |

Mean tree height is **9.31 m**. Tree 2 is about twice as tall as the other two and has the largest crown and stem.

<table>
  <tr>
    <td><img src="results/figures/tree1_tree_scheme.png" alt="Tree 1 parameters"></td>
    <td><img src="results/figures/tree2_tree_scheme.png" alt="Tree 2 parameters"></td>
    <td><img src="results/figures/tree3_tree_scheme.png" alt="Tree 3 parameters"></td>
  </tr>
</table>

![Comparison of tree parameters](results/figures/comparison_trees.png)

## Method

```mermaid
flowchart LR
    A[PLY point clouds] --> B[Height normalization]
    B --> C[Stem location and DBH]
    B --> D[Crown base height]
    D --> E[Crown width and volume]
    C --> F[Bole volume]
    D --> F
```

| Metric | How it is estimated |
|---|---|
| **Height normalization** | Subtracts the median elevation of ground points within 3 m of each tree |
| **TH** | Maximum normalized height |
| **DBH, X, Y** | Circle fit, with outlier trimming, to a thin slice at 1.3 m |
| **CBH** | First level above 1 m where four consecutive 0.25 m layers exceed a width threshold (30% of the 95th-percentile layer width) |
| **CW** | Mean of the X and Y extents of the crown points |
| **CV** | Number of occupied crown voxels × voxel volume (0.10 m voxels) |
| **BCV** | Sum of cylindrical stem sections up to CBH, plus an extra 0.5 m section using the last diameter |

Crown-volume sensitivity is tested with voxel sizes of 0.05, 0.10, 0.20 and 0.30 m. Full details are in [docs/methodology.md](docs/methodology.md).

## Getting Started

### Input data

The point clouds are **not included** in this repository. You need four files:

| File | Content |
|---|---|
| `Ground.ply` | Ground points |
| `tree1.ply`, `tree2.ply`, `tree3.ply` | One segmented tree each |

File names are case-sensitive on Linux and Colab.

### Run on Google Colab (recommended)

1. Open `notebooks/tree_parameter_analysis.ipynb` in Colab.
2. Upload the four PLY files to `/content`.
3. Check `GLOBAL_SHIFT` (see the note below).
4. Run all cells.

### Run locally

```bash
git clone https://github.com/KianaAbbasabadi/lidar-individual-tree-analysis.git
cd lidar-individual-tree-analysis
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/tree_parameter_analysis.ipynb
```

Place the PLY files in `data/input/` and set `DATA_DIR = Path("../data/input")`. Outputs are written to the same folder. Skip the last cell, which only works on Colab.

> **Note:** `GLOBAL_SHIFT` is set to `[998.77, 1997.64, 0.0]`, the CloudCompare shift of the original data. It is added automatically when all X values are below 500. Change it to match your own export.

For optional interactive 3D views, install `open3d` and set `SHOW_3D = True`.

## Repository Structure

```text
├── data/          # Input data instructions
├── docs/          # Methodology
├── notebooks/     # Analysis notebook
├── results/       # Figures and parameter table
└── requirements.txt
```

## Limitations

- Ground filtering and tree segmentation are done beforehand and are not part of this notebook.
- Results have not been validated against field measurements.
- Crown volume depends strongly on voxel size and point density.
- The method has only been applied to three trees; thresholds may need tuning for other data.

## Author

**Kiana Abbasabadi** · [GitHub](https://github.com/KianaAbbasabadi)

## License

Released under the [MIT License](LICENSE).
