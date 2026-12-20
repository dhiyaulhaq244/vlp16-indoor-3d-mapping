# Results and Limitations

## 1. Project Overview

This project investigates indoor 3D mapping using a Velodyne VLP-16 LiDAR sensor and KISS-ICP odometry.

The experiment focuses on reconstructing the geometric structure of a classroom using LiDAR-only data, without relying on wheel encoders, IMU, GNSS, or external positioning systems.

The overall workflow consists of:

1. LiDAR data acquisition.
2. LiDAR odometry estimation using KISS-ICP.
3. Global point cloud reconstruction.
4. Spatial filtering and classroom region cropping.
5. Geometric evaluation using RANSAC.

## 2. Experimental Results

### 2.1 Data Acquisition

The classroom dataset was recorded on November 27, 2026.

| Parameter | Result |
|---|---|
| Sensor | Velodyne VLP-16 |
| Rotation speed | 600 RPM |
| Recording format | MCAP |
| Dataset size | Approximately 2.4 GiB |
| Recording duration | Approximately 347.09 seconds |
| Point cloud frames | 3,442 |
| Point cloud topic | `/velodyne_points` |

The sensor was mounted on a tripod placed on a manually pushed trolley.

### 2.2 LiDAR Odometry

KISS-ICP was used to estimate the sensor trajectory from consecutive LiDAR point clouds.

| Metric | Result |
|---|---:|
| Odometry poses | 3,217 |
| Input point cloud frames | 3,442 |
| Total trajectory length | 69.46 m |
| Start-to-end displacement | 0.04 m |

The estimated trajectory is visually connected and geometrically plausible for the observed indoor movement.

However, no ground truth trajectory is available to establish absolute positioning accuracy.

### 2.3 Global Point Cloud Reconstruction

The point cloud reconstruction produced three main outputs:

| Reconstruction stage | Number of points |
|---|---:|
| Baseline reconstruction | 817,368 |
| Range-filtered reconstruction (10 m) | 387,086 |
| Final classroom map (V2) | 355,115 |

The final V2 map was selected as the primary representation of the classroom.

### 2.4 Classroom Map Dimensions

The final classroom point cloud has the following approximate dimensions:

| Axis | Minimum | Maximum | Dimension |
|---|---:|---:|---:|
| X | -9.15 m | 0.95 m | 10.10 m |
| Y | -3.40 m | 4.15 m | 7.55 m |
| Z | -1.62 m | 2.44 m | 4.06 m |

These values describe the spatial bounding dimensions of the cropped point cloud. They should not be interpreted as independently verified architectural measurements.

## 3. Geometric Evaluation Results

RANSAC was used to identify dominant planar structures in the final V2 point cloud.

The floor plane was identified based on its nearly horizontal orientation and spatial coverage.

### 3.1 Floor Plane

| Metric | Result |
|---|---:|
| Floor inliers | 55,577 |
| Median residual | 0.02374 m |
| 95th percentile residual | 0.04685 m |
| Maximum residual | 0.05484 m |

The detected floor points cover approximately 10.01 m in the X direction and 7.54 m in the Y direction.

The residual values indicate internal consistency between the selected floor points and the fitted plane.

### 3.2 Additional Planar Structures

Eight additional dominant planes were detected after the initial floor extraction.

Their orientations indicate:

- Four predominantly vertical planes, consistent with the principal wall directions.
- Four predominantly horizontal planes, potentially associated with furniture or other horizontal structures.

These interpretations are based on plane orientation and visual inspection. RANSAC alone does not establish the physical identity of each detected surface.

## 4. Visual Reconstruction Results

Visual inspection of the final V2 point cloud indicates that the main classroom geometry is represented.

The reconstructed map contains:

- A largely continuous floor.
- The surrounding classroom walls.
- Desk and chair structures.
- Window regions.
- Some visible points beyond the classroom boundaries.

Some nearby furniture structures appear merged because of their proximity and the sensor's movement through the central part of the classroom.

The project prioritizes the overall geometric representation of the classroom rather than complete semantic separation of individual objects.

## 5. Experimental Limitations

The following limitations affect the interpretation of the results.

### 5.1 LiDAR Sensor Limitation

One of the 16 laser channels appeared to produce no visible line during point cloud inspection.

The missing channel is an observed characteristic of the recorded data. Its underlying hardware cause has not been conclusively verified.

### 5.2 Odometry Limitation

The trajectory is generated using LiDAR-only odometry.

Without an independent reference trajectory, absolute trajectory error, accumulated drift, and absolute positioning accuracy cannot be quantified.

### 5.3 Motion Distortion

Motion deskewing was disabled in the baseline KISS-ICP configuration.

Consequently, sensor movement during an individual scan may introduce geometric distortion.

### 5.4 Manual Sensor Movement

The LiDAR was moved manually using a trolley.

Variations in movement speed, direction, and sensor orientation may affect point cloud registration and reconstruction consistency.

### 5.5 Data Correspondence

The original dataset contains 3,442 point cloud frames, while the odometry output contains 3,217 poses.

Only frames with exactly matching timestamps were used for reconstruction. No interpolation was applied.

### 5.6 Reconstruction and Filtering

Voxel downsampling reduces point density and may remove fine geometric details.

The classroom boundary was also defined through manual coordinate-based cropping. Therefore, the final map depends on the selected spatial limits.

### 5.7 Geometric Evaluation

RANSAC evaluates the consistency of detected planar structures.

The resulting residuals do not establish absolute geometric accuracy because no independently measured reference surfaces are available.

## 6. Overall Discussion

The experiment demonstrates a complete LiDAR-only indoor mapping workflow using a VLP-16 sensor and KISS-ICP.

The resulting point cloud represents the main geometric structures of the classroom, while RANSAC analysis identifies a dominant floor plane and additional planar structures consistent with the room's walls and furniture.

The floor residual statistics suggest that the selected floor points are relatively consistent with a fitted plane.

Nevertheless, the absence of ground truth prevents quantitative validation of absolute trajectory and mapping accuracy.

The results should therefore be interpreted as a demonstration of indoor point cloud reconstruction and internal geometric consistency rather than a validated measurement of architectural dimensions.

## 7. Conclusion

This project successfully demonstrates indoor 3D point cloud reconstruction using a Velodyne VLP-16 LiDAR sensor and KISS-ICP odometry.

The final classroom-focused map contains 355,115 points and represents an approximate spatial extent of 10.10 m × 7.55 m × 4.06 m.

Geometric evaluation using RANSAC identifies a nearly horizontal floor plane and additional dominant planes consistent with the classroom's principal wall orientations.

The experiment establishes the feasibility of producing a structured indoor 3D representation using LiDAR-only odometry under the tested conditions.

Further validation using an independent reference system would be necessary to establish absolute mapping accuracy and quantify trajectory drift.