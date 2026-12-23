<div align="center">

# LiDAR Individual Tree Parameter Analysis

**Individual-tree metrics from terrestrial / airborne LiDAR point clouds**

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A reproducible notebook workflow for estimating and comparing structural parameters of three individual trees from PLY point clouds.

</div>

---

## Overview

This project calculates structural metrics for three segmented tree point clouds using Python. A ground point cloud is used to estimate local ground elevation, while each tree cloud is used to derive stem, crown, height, and volume-related measurements.

The workflow produces:
- Individual tree parameter estimates.
- A combined CSV table and Excel exports.
- Crown-volume sensitivity results for multiple voxel sizes.
- Annotated tree diagrams and per-tree parameter plots.
- A six-metric comparison chart and a spatial height map.

> **Scope:** The notebook expects pre-existing PLY files for the ground and three individual trees. Point-cloud acquisition, classification, ground filtering, and individual-tree segmentation are upstream inputs and are not performed by this notebook.

## Input data

Place the following four files in the notebook's data directory (or update `DATA_DIR` in the notebook):

| File | Description |
|---|---|
| `Ground.ply` | Ground points used for local height normalization |
| `tree1.ply` | Segmented point cloud for tree 1 |
| `tree2.ply` | Segmented point cloud for tree 2 |
| `tree3.ply` | Segmented point cloud for tree 3 |

The point clouds are not included in this repository. Add your own data locally; do not commit large or restricted source datasets.

## Metrics

| Abbreviation | Meaning | Unit |
|---|---|---|
| TH | Total tree height | m |
| CW | Crown width (mean of X and Y extents) | m |
| DBH | Diameter at breast height (1.3 m) | m |
| CBH | Crown base height | m |
| CV | Crown volume estimated by voxel occupancy | m³ |
| BCV | Bole volume estimated by layered stem sections | m³ |
| X, Y | Estimated stem-center coordinates | m |

## Workflow

1. **Load PLY files** and read XYZ coordinates.
2. **Apply the configured global shift** when coordinates appear to be in the shifted local coordinate system.
3. **Normalize heights** using nearby ground points for each tree.
4. **Estimate stem position** from points between 0.6 m and 2.0 m above local ground.
5. **Estimate DBH** by fitting a circle to stem points around the 1.3 m level.
6. **Voxelize the tree cloud** using the configured reference voxel size.
7. **Estimate CBH** from consecutive horizontal layers whose XY spread exceeds the computed threshold.
8. **Estimate crown width and crown volume**, then calculate bole volume from layered stem sections.
9. **Run voxel sensitivity analysis** at 0.05, 0.10, 0.20, and 0.30 m.
10. **Export tables and figures** for interpretation and comparison.

The Otsu threshold is also calculated and shown in the voxel-height distribution plots; the CBH value in the current implementation is selected by the consecutive-layer spread criterion described above.

## Quick start

### 1. Clone the repository

```bash
git clone https://github.com/KianaAbbasabadi/lidar-individual-tree-analysis.git
cd lidar-individual-tree-analysis
```

### 2. Create an environment and install dependencies

```bash
python -m venv .venv
```

Activate it, then run:

```bash
pip install -r requirements.txt
```

### 3. Add the input files

Place `Ground.ply`, `tree1.ply`, `tree2.ply`, and `tree3.ply` in the folder configured by `DATA_DIR`.

### 4. Run the notebook

Open the project notebook in Jupyter or Google Colab and execute the cells in order. Update `DATA_DIR` and `GLOBAL_SHIFT` if your files require different settings.

For optional interactive 3D windows, install Open3D separately, set `SHOW_3D = True`, and run in a desktop environment with graphical display support.

## Outputs

The notebook writes its outputs to the configured working directory, including:

- `tree_parameters.csv`
- `tree1_tree_scheme.png`, `tree2_tree_scheme.png`, `tree3_tree_scheme.png`
- `tree1_parameters.png`, `tree2_parameters.png`, `tree3_parameters.png`
- `comparison_trees.png`
- `height_map.png`
- `voxel_sensitivity.xlsx`
- `tree_parameters.xlsx` (created from the CSV export)
- `Project4_Results.zip` (Google Colab download cell)

See [results/README.md](results/README.md) for the output inventory.

## Repository structure

```text
.
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
├── data/
│   ├── input/
│   └── README.md
├── docs/
│   └── methodology.md
├── notebooks/
│   ├── Code4.ipynb  # original notebook, unchanged
│   └── README.md
└── results/
    ├── figures/
    ├── tables/
    └── README.md
```

## Reproducibility notes

- Reference voxel size: **0.10 m**.
- Layer thickness: **0.25 m**.
- Crown-volume sensitivity voxel sizes: **0.05, 0.10, 0.20, and 0.30 m**.
- The notebook's configured global shift is `[998.77, 1997.64, 0.0]`; verify it against the coordinate convention of your own PLY exports.
- The notebook requires at least three non-collinear points at DBH height and nearby ground points within its configured search radius.
- Results depend on the input point clouds, point density, segmentation quality, coordinate reference, and parameter settings.

## Limitations

This workflow analyzes three already-segmented tree clouds. It does not evaluate segmentation accuracy against reference labels, and it does not independently validate the derived tree metrics against field measurements. The voxel-based crown volume is an occupancy estimate whose value changes with voxel size.

## Author

**Kiana Abbasabadi**

---

If you use or adapt this workflow, please cite this repository and describe the input point-cloud source and processing settings used.


## Result previews

### Individual tree diagrams

![Tree 1](results/figures/tree1_tree_scheme.png)

![Tree 2](results/figures/tree2_tree_scheme.png)

![Tree 3](results/figures/tree3_tree_scheme.png)

### Parameter and comparison figures

![Tree parameter comparison](results/figures/comparison_trees.png)

![Height map](results/figures/height_map.png)

The full-resolution figures are available in [`results/figures/`](results/figures/), and the tabular metrics are in [`results/tables/tree_parameters.csv`](results/tables/tree_parameters.csv).
