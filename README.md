# Lefkandi Toumba — OpenFOAM Cases (Wind Loading / Angle of Attack)

This repository provides the OpenFOAM cases and STL geometries used to study
the wind-loading on the Toumba Building at Lefkandi (Early Iron Age, ~10th c.
BCE), at five wind incidences (0°, 45°, 90°, 135°, 180°) and at both
**wind-tunnel scale** (1:500, Re_H ≈ 6.6×10³) and **field scale** (1:1,
Re_H ≈ 6.7×10⁶).

A. Pierattini, G. Blois, M. Hasegawa, D.K. Fytanidis, H. Sakaue (2026),
*Wind, Orientation, and Design in Early Iron Age Greece: A Fluid-Dynamics
Approach* (submitted)

---

## Repository layout

```
.
├── README.md                          ← this file
├── NEW_CASES_README.md                ← detailed setup of WT/FS per-tier cases
│
├── LefkandiToumbaOpenFOAMcases/       ← original single example case
│   ├── 0/                             initial / boundary fields
│   ├── constant/                      transport + turbulence properties + inlet profile
│   └── system/                        controlDict, fvSchemes, fvSolution,
│                                      blockMeshDict, snappyHexMeshDict,
│                                      decomposeParDict, surfaceFeatureExtractDict, ...
│
├── geometry files/                    ← STL geometries (1:500 scale, by angle)
│   ├── Lefkandi_0deg.stl
│   ├── Lefkandi_45deg.stl
│   ├── Lefkandi_90deg.stl
│   ├── Lefkandi_m45deg.stl            (135° apse-into-wind diagonal)
│   └── Lefkandi_m0deg.stl             (180° apse-into-wind)
│
├── WT_cases/                          ← Wind-tunnel mesh-convergence ladder
│   ├── coarse/                         4 complete cases, one per mesh tier
│   ├── medium/
│   ├── fine/
│   ├── xfine/
│   ├── _per_angle_STL/                5 STL files (1:500 model)
│   └── _per_angle_snappyHexMeshDict/  5 snappy dicts (box extents per angle)
│
└── FS_cases/                          ← Field-scale mesh-convergence ladder
    ├── coarse/                         3 complete cases, one per mesh tier
    ├── medium/
    ├── fine/
    ├── _per_angle_STL/                5 STL files (full-scale geometry)
    └── _per_angle_snappyHexMeshDict/  5 snappy dicts
```

Each `WT_cases/<tier>/` and `FS_cases/<tier>/` is a complete, runnable OpenFOAM
case (`0/` + `constant/` + `system/` + a `submit_simpleFoam.pbs` example PBS
job script for ALCF Crux). The per-angle STL and snappy dictionaries are
maintained separately because they are the only files that change with wind
orientation — see **Reproducing a case** below.

---

## Mesh-tier resolutions

### Wind tunnel (1:500 model, H = 18.3 mm, U_∞ = 5.5 m/s, Re_H ≈ 6.6×10³)

Domain: 1.094 m × 0.61 m × 0.91 m (Notre Dame Hessert Lab geometry).

| Tier        | bg Δ (mm) | bg cells               | Bldg-surface Δ   | Final mesh (M cells) |
|-------------|----------:|------------------------|------------------|---------------------:|
| coarse      |     22.3  | 49 × 27 × 41 ≈ 54 k    | 0.70 mm (≈ H/26) | 2.5                  |
| medium      |     15.0  | 73 × 41 × 61 ≈ 183 k   | 0.47 mm (≈ H/39) | 8.3                  |
| fine        |      9.9  | 110 × 61 × 91 ≈ 611 k  | 0.31 mm (≈ H/59) | 27.6                 |
| extra-fine  |      8.0  | 137 × 76 × 114 ≈ 1.19 M| 0.25 mm (≈ H/73) | 53.2                 |

Uniform refinement ratio r ≈ 1.4 between successive tiers (suitable for
Roache GCI analysis).

### Field scale (1:1, H = 9.776 m, U_H = 10 m/s, Re_H ≈ 6.7×10⁶)

Domain: 350 m × 200 m × 100 m (AIJ/COST 732 best-practice extents).

| Tier   | bg Δ (m) | bg cells              | Bldg-surface Δ | Final mesh (M cells) |
|--------|---------:|-----------------------|----------------|---------------------:|
| coarse |     5.0  | 70 × 40 × 20 ≈ 56 k   | 0.156 m        | 5–8                  |
| medium |     3.5  | 100 × 57 × 28 ≈ 160 k | 0.109 m        | 15–21                |
| fine   |     2.5  | 140 × 80 × 40 ≈ 448 k | 0.078 m        | 42–57                |

Refinement ratios r ≈ 1.43, 1.40.

---

## Reproducing a case

Pick a mesh tier and a wind angle:

```bash
# Example: reproduce the wind-tunnel FINE mesh at 90° (broadside)
cp -r WT_cases/fine          my_run
cp    WT_cases/_per_angle_STL/Lefkandi_90deg_model.stl              my_run/constant/triSurface/
cp    WT_cases/_per_angle_snappyHexMeshDict/snappyHexMeshDict.90deg my_run/system/snappyHexMeshDict

cd my_run
# (optional) adjust system/decomposeParDict numberOfSubdomains to match your machine
qsub submit_simpleFoam.pbs                        # ALCF Crux example
# — or run interactively, in roughly this order:
# blockMesh
# surfaceFeatureExtract
# decomposePar -copyZero
# mpiexec -np 128 snappyHexMesh -overwrite -parallel
# reconstructParMesh -constant -mergeTol 1e-6
# rm -rf processor*
# decomposePar -force
# mpiexec -np 128 simpleFoam -parallel
# reconstructPar -latestTime
```

For a **field-scale** case, substitute `FS_cases/<tier>/` and the matching
`FS_cases/_per_angle_*/` files.

---

## Numerical setup (summary)

| Aspect                     | Choice                                              |
|----------------------------|-----------------------------------------------------|
| Solver                     | `simpleFoam` (steady, incompressible RANS)          |
| Turbulence closure         | k–ω SST (Menter, 1994)                              |
| Convective scheme (U)      | `bounded Gauss linearUpwindV grad(U)`               |
| Convective scheme (k, ω)   | `bounded Gauss upwind`                              |
| Pressure-velocity coupling | SIMPLE                                              |
| Wall function (ν_t)        | `nutUSpaldingWallFunction`                          |
| Wall function (ω)          | `omegaWallFunction`                                 |
| Mesh generator             | `snappyHexMesh` (parallel)                          |
| Target y+ at building      | 30 ≤ y+ ≤ 200 (WT);  100 ≤ y+ ≤ 500 (FS)            |
| Hardware (reference)       | ALCF Crux (AMD EPYC 7763, Cray-MPICH 9.0.1)         |

Inlet boundary condition: a `codedFixedValue` patch reads the PIV-measured
streamwise-velocity profile at the −3H station from
`constant/inletProfile.dat` and computes the corresponding k and ω
point-wise. For field-scale cases, the same profile is rescaled to the
target U_H and to the full-scale domain dimensions.

See `NEW_CASES_README.md` for additional notes (per-tier file inventory,
recommended PBS resources, etc.).

---

## Auxiliary data

- PIV measurements (Notre Dame Hessert Lab, 1:500 model) were used to
  drive the WT inflow BC and to validate the CFD profiles at 5 stations
  (−3H, 0H, 3H, 5H, 8H downstream of the leading edge).
- 5 wind orientations are studied at both scales: 0° (apse-downstream),
  45°, 90° (broadside), 135° (apse-into-wind diagonal), 180° (apse-into-wind).

---

## License

The case files and STL geometries are provided for research reproducibility.
Please cite the JAS paper above when using these data.
