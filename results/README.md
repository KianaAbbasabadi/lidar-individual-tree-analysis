# Results

The notebook generates the following deliverables in its working directory.

## Figures

- `tree1_tree_scheme.png`, `tree2_tree_scheme.png`, `tree3_tree_scheme.png`: annotated tree diagrams showing the estimated structural dimensions.
- `tree1_parameters.png`, `tree2_parameters.png`, `tree3_parameters.png`: side-view point distribution, voxel-height histogram, and parameter summary for each tree.
- `comparison_trees.png`: comparison of TH, CW, DBH, CBH, CV, and BCV across the three trees.
- `height_map.png`: spatial distribution of tree points colored by height above local ground.

## Tables

- `tree_parameters.csv` and `tree_parameters.xlsx`: consolidated tree metrics.
- `voxel_sensitivity.xlsx`: crown voxel count and crown-volume estimates for voxel sizes 0.05, 0.10, 0.20, and 0.30 m.

Generated files are not committed automatically. After running the notebook, copy selected final figures into `results/figures/` and tables into `results/tables/` if you want to version the deliverables. Keep large raw point clouds out of the repository.
