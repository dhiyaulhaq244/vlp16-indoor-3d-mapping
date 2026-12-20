# Geometric Evaluation

## 1. Overview

Geometric evaluation is performed to examine the structural consistency of the reconstructed classroom point cloud.

The evaluation uses the final V2 point cloud and the Random Sample Consensus (RANSAC) algorithm to identify dominant planar surfaces.

The main objectives are:

1. Identify the dominant floor plane.
2. Measure the residual distance of floor points from the fitted plane.
3. Identify dominant horizontal and vertical surfaces.
4. Examine whether the detected planes are geometrically consistent with the classroom structure.

The evaluation is performed using Open3D and Python.

## 2. Evaluation Input

The primary input is the final classroom point cloud:

```text
classroom_only_v2_voxel_005m.ply
```

The point cloud contains:

- 355,115 points.
- XYZ coordinates.
- A voxel downsampling size of 0.05 m.
- An approximate spatial extent of 10.10 m × 7.55 m × 4.06 m.

The original V2 point cloud is preserved. RANSAC results are used for geometric analysis and visualization rather than modifying the original reconstruction.

## 3. RANSAC Plane Detection

RANSAC is used to estimate planes from the point cloud.

A plane is represented by:

\[
ax+by+cz+d=0
\]

where \(a\), \(b\), and \(c\) define the plane normal, while \(d\) represents its offset from the origin.

The perpendicular distance of a point to the plane is:

\[
r=\frac{|ax+by+cz+d|}{\sqrt{a^2+b^2+c^2}}
\]

Points within the selected distance threshold are classified as inliers.

Repeated plane extraction is used to identify additional dominant surfaces after previously detected inliers are excluded.

## 4. Floor Plane Evaluation

The first dominant plane is interpreted as the classroom floor based on its nearly horizontal orientation and spatial coverage.

The fitted plane coefficients are:

\[
\begin{aligned}
a &= 0.02598152\\
b &= 0.00379786\\
c &= 0.99965521\\
d &= 1.07770068
\end{aligned}
\]

The corresponding normal vector is approximately:

\[
n=
\begin{bmatrix}
0.02598\\
0.00380\\
0.99966
\end{bmatrix}
\]

The normal vector is predominantly aligned with the Z-axis, indicating a nearly horizontal plane.

### Floor point distribution

A subsequent floor inlier analysis produced the following results:

| Metric | Result |
|---|---:|
| Number of floor inliers | 55,577 |
| X minimum | -9.0637 m |
| X maximum | 0.9467 m |
| Y minimum | -3.3911 m |
| Y maximum | 4.1495 m |
| Z minimum | -1.1295 m |
| Z maximum | -0.8276 m |

The detected floor points cover approximately 10.01 m in the X direction and 7.54 m in the Y direction.

This coverage is close to the dimensions of the selected classroom region.

## 5. Floor Residual Analysis

The residual is the perpendicular distance between an inlier point and the fitted floor plane.

The measured residual statistics are:

| Metric | Result |
|---|---:|
| Median residual | 0.02374 m |
| 95th percentile residual | 0.04685 m |
| Maximum residual | 0.05484 m |

The median residual is approximately 2.37 cm, while the 95th percentile is approximately 4.68 cm.

These values indicate that the selected floor points are relatively consistent with the fitted plane.

However, residual values describe the internal fit of the reconstructed points to the estimated plane. They do not represent absolute floor measurement errors because no independent ground truth surface is available.

## 6. Additional Dominant Plane Detection

After extracting the initial floor plane, RANSAC is applied iteratively to the remaining point cloud to identify additional dominant surfaces.

Eight additional planes were detected.

### Detected plane characteristics

| Plane | Normal vector (approximately) | Inliers | Orientation |
|---|---|---:|---|
| 1 | (0.0052, -0.0005, 1.0000) | 21,498 | Horizontal |
| 2 | (0.0026, -0.0112, 0.9999) | 22,163 | Horizontal |
| 3 | (-0.0055, 0.9999, 0.0102) | 24,194 | Vertical |
| 4 | (-0.0035, 1.0000, 0.0014) | 25,174 | Vertical |
| 5 | (1.0000, 0.0022, 0.0066) | 18,315 | Vertical |
| 6 | (0.0142, -0.0142, 0.9998) | 14,536 | Horizontal |
| 7 | (0.0168, 0.0008, 0.9999) | 15,420 | Horizontal |
| 8 | (0.9989, 0.0191, -0.0424) | 15,028 | Vertical |

The normal vectors indicate four additional predominantly horizontal planes and four predominantly vertical planes.

The vertical planes have normals that are largely aligned with the X or Y axes. This is consistent with the principal orientations expected from rectangular room walls.

The additional horizontal planes may correspond to furniture surfaces or other approximately horizontal structures. They are not automatically interpreted as the classroom ceiling.

## 7. Visual Inspection

The RANSAC inlier visualization is used to inspect the spatial distribution of the detected planes.

The visualization shows:

- A dominant floor surface.
- Several vertical surfaces consistent with the classroom walls.
- Horizontal structures associated with furniture or other objects.
- Remaining points that do not belong to the selected dominant planes.

Points that are not assigned to a selected RANSAC plane remain outside the corresponding inlier groups.

These unclassified points are not necessarily measurement errors. They may represent furniture details, irregular surfaces, incomplete observations, or structures that do not form sufficiently large planar regions.

The visualization is used as a diagnostic representation and does not replace the original V2 point cloud.

## 8. Limitations

The geometric evaluation has several limitations:

1. **No external reference:** The fitted planes cannot establish absolute geometric accuracy without independently measured reference surfaces.
2. **RANSAC dependence:** Plane detection depends on the selected distance threshold, sample selection, and inlier distribution.
3. **Surface overlap:** Furniture and nearby structures may produce overlapping or fragmented planar regions.
4. **Incomplete observations:** Occlusion and sensor viewing direction can affect the distribution of detected points.
5. **Plane interpretation:** A detected plane is classified based on its orientation and spatial context; its physical identity is not established by RANSAC alone.

The detected plane count and residual statistics should therefore be interpreted as geometric consistency indicators rather than a complete validation of mapping accuracy.

## 9. Summary

RANSAC analysis identifies a dominant nearly horizontal plane that is consistent with the classroom floor.

The floor inlier points cover approximately the full horizontal extent of the selected classroom region. Their median residual from the fitted plane is approximately 2.37 cm, with a 95th percentile residual of approximately 4.68 cm.

Additional plane extraction identifies four predominantly vertical planes consistent with the principal wall orientations, along with other horizontal surfaces.

Overall, the results support the geometric plausibility of the reconstructed classroom point cloud. They do not establish absolute mapping accuracy because no independent ground truth measurements are available.