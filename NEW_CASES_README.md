# Mesh-convergence and field-scale CFD cases (revision)

This directory tree complements the original `LefkandiToumbaOpenFOAMcases/`
example case with the **complete set of mesh tiers** used in the revised
manuscript's grid-convergence study, at both **wind-tunnel** and
**field-scale** Reynolds numbers.

## Layout

```
WT_cases/
  coarse/   medium/   fine/   xfine/         # 4 wind-tunnel mesh tiers
  _per_angle_STL/                            # 5 STL files (0/45/90/m45/m0 deg)
  _per_angle_snappyHexMeshDict/              # 5 snappy dicts (box extents per angle)

FS_cases/
  coarse/   medium/   fine/                  # 3 field-scale mesh tiers
  _per_angle_STL/                            # 5 STL files
  _per_angle_snappyHexMeshDict/              # 5 snappy dicts
```

Each `<tier>/` is a complete OpenFOAM case:

```
<tier>/
  0/             U  p  k  omega  nut
  constant/      transportProperties  turbulenceProperties  inletProfile.dat
  system/        controlDict  blockMeshDict  snappyHexMeshDict  fvSchemes
                 fvSolution  decomposeParDict  surfaceFeatureExtractDict ...
  submit_simpleFoam.pbs    (PBS job script, ALCF Crux example)
```

## Mesh tier resolutions

### Wind-tunnel (model H = 18.3 mm, domain 1.094 m × 0.61 m × 0.91 m)

| Tier | bg Δ (mm) | bg cells | Bldg-surface Δ | Final mesh (M cells) |
|---|---|---|---|---|
| coarse     | 22.3 | 49 × 27 × 41   = 54 k  | 0.70 mm (≈ H/26) | 2.5  |
| medium     | 15.0 | 73 × 41 × 61   = 183 k | 0.47 mm (≈ H/39) | 8.3  |
| fine       |  9.9 | 110 × 61 × 91  = 611 k | 0.31 mm (≈ H/59) | 27.6 |
| xfine      |  8.0 | 137 × 76 × 114 = 1.19 M| 0.25 mm (≈ H/73) | 53.2 |

Uniform refinement ratio r ≈ 1.4 between successive tiers.

### Field-scale (full-scale H = 9.776 m, domain 350 m × 200 m × 100 m)

| Tier | bg Δ (m) | bg cells | Bldg-surface Δ | Final mesh (M cells) |
|---|---|---|---|---|
| coarse | 5.0 |  70 × 40 × 20 = 56 k  | 0.156 m | 5–8   |
| medium | 3.5 | 100 × 57 × 28 = 160 k | 0.109 m | 15–21 |
| fine   | 2.5 | 140 × 80 × 40 = 448 k | 0.078 m | 42–57 |

## To reproduce a case

1. Copy the desired `<tier>/` into a working directory.
2. Copy the STL for the desired wind orientation from `_per_angle_STL/` into
   `constant/triSurface/`.
3. Copy the corresponding `snappyHexMeshDict.<angle>` from
   `_per_angle_snappyHexMeshDict/` into `system/snappyHexMeshDict`.
4. (Optional) Edit `system/decomposeParDict` `numberOfSubdomains` to match
   your run.
5. Run, e.g.:
   ```
   blockMesh
   surfaceFeatureExtract
   decomposePar
   mpiexec -np 128 snappyHexMesh -overwrite -parallel
   reconstructParMesh -constant
   rm -rf processor*
   decomposePar -force
   mpiexec -np 128 simpleFoam -parallel
   reconstructPar -latestTime
   ```

The included `submit_simpleFoam.pbs` is an ALCF Crux example PBS script
that runs all of the above sequentially.

## Notes

- `constant/inletProfile.dat` for WT cases is the PIV-measured boundary-layer
  profile at the −3H station (Hessert Lab); `codedFixedValue` BC in `0/U`,
  `0/k`, `0/omega` reads this file at every cell.
- For FS cases, `inletProfile.dat` is the same WT profile rescaled to the
  field-scale dimensions and target wind speed (U_H = 10 m/s by default).
- All cases use `k–ω SST` turbulence closure with `nutUSpaldingWallFunction`
  and `omegaWallFunction` wall functions.
