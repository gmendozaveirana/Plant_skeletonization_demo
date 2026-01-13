# Point Cloud → Parameter → Skeleton (PointNet + Chamfer Refinement)

This repository contains a small, notebook-first demo inspired by papers that infer
structured / parameterized plant representations from 3D scans.

## What it does
Given a 2D point cloud "scan" of a toy plant (a V-shaped stem + two branches), the notebook:
1. Trains a PointNet-style model (permutation-invariant) to predict the branch angle
2. Converts the predicted angle into a skeleton (stem + branches)
3. Optionally refines the angle at test time by minimizing Chamfer distance between:
   - the input point cloud
   - the generated skeleton point set

## How to run
1. Create a Python env (3.10+ recommended)
2. Install deps: `pip install -r requirements.txt`
3. Open and run `pointnet_skeleton_demo.ipynb`

## Key concepts demonstrated
- Synthetic procedural data generation (+ noise, + occlusion)
- PointNet-style permutation invariance (max pooling across points)
- Parameterized representation (angle) → geometry (skeleton)
- Test-time optimization via Chamfer distance

## Limitations
- Toy 2D geometry
- Fixed topology (single V)
- Not a full L-system / recursive tree decoding pipeline