# Methodology

## 1. Input and coordinate handling

The analysis reads one ground point cloud (`Ground.ply`) and three segmented tree point clouds (`tree1.ply`, `tree2.ply`, and `tree3.ply`) using `plyfile`. XYZ coordinates are assembled into NumPy arrays. The configured CloudCompare global shift is added when the input X coordinate values indicate shifted local coordinates.

The three tree clouds are combined to determine a common local origin. Ground and tree coordinates are translated relative to that origin. For each tree, nearby ground points are selected within a 3 m horizontal radius around the tree's median XY location; the median elevation of those ground points is used to normalize the tree's height.

## 2. Stem location and DBH

Stem points are initially identified between 0.6 m and 2.0 m above local ground. Their median XY coordinate defines the estimated stem center. A 0.6 m horizontal-radius mask is used to isolate stem points.

DBH is estimated from stem points within 0.05 m of the 1.3 m height level. A least-squares circle fit is applied to those points, with an outlier-trimming pass. The fitted circle diameter is reported as DBH, and its center is used for the reported X and Y stem coordinates.

## 3. Tree height and crown metrics

Total height (TH) is the maximum normalized Z value in the tree cloud.

Crown base height (CBH) is estimated by dividing the cloud into horizontal layers of thickness 0.25 m. For each sufficiently populated layer, the mean of the X and Y percentile spans (2nd to 98th percentiles) is calculated. A threshold equal to 30% of the 95th percentile of these layer widths is used. CBH is the first level above 1 m for which four consecutive layer widths exceed this threshold.

Crown width (CW) is the mean of the X and Y extents of the points at or above CBH.

## 4. Voxel-based volume estimates

Voxel centers are calculated by assigning points to grid cells and retaining unique occupied cells.

- **Crown volume (CV):** number of occupied crown voxels multiplied by the voxel volume, using the reference voxel size of 0.10 m.
- **Bole volume (BCV):** estimated by accumulating circular cross-sectional volumes along the stem in 0.25 m layers, using fitted stem diameters where sufficient points are available.

A sensitivity analysis recalculates crown volume using voxel sizes of 0.05 m, 0.10 m, 0.20 m, and 0.30 m.

## 5. Visual and tabular outputs

The notebook creates individual annotated tree diagrams, per-tree parameter plots, a six-variable comparison chart, and a height map. It also exports a consolidated CSV table and Excel workbooks for the tree metrics and voxel sensitivity analysis.

## 6. Important interpretation notes

- The Otsu threshold is calculated from voxel-center heights and displayed in the histogram; it is not the criterion used to select CBH in the current code.
- The input tree clouds are assumed to be segmented before this notebook is run.
- CV is an occupied-voxel estimate and is resolution-dependent.
- The quality of the local ground estimate and the completeness of the stem points influence height and DBH estimates.
- The workflow does not itself report accuracy against field-measured reference values.
