# Odometry Processing

## 1. Overview

LiDAR odometry is performed using KISS-ICP (Keep It Simple and Straightforward ICP) to estimate the motion of the Velodyne VLP-16 sensor during data acquisition.

The algorithm estimates the relative motion between consecutive point clouds and accumulates these transformations to produce a continuous trajectory in the odometry coordinate frame.

This project uses LiDAR-only odometry. No wheel encoder, IMU, GNSS, or external positioning system is used.

## 2. Input Dataset

The odometry process uses the recorded classroom dataset:

- **Dataset:** `0_classroom_02_2026_11_27-13_45_58.mcap`
- **Input topic:** `/velodyne_points`
- **Message type:** `sensor_msgs/msg/PointCloud2`
- **Sensor frame:** `velodyne`
- **ROS 2 distribution:** Lyrical
- **Processing framework:** KISS-ICP

The original MCAP dataset is preserved separately from the processing outputs.

## 3. KISS-ICP Configuration

The baseline configuration was selected to process the indoor classroom dataset without motion deskewing.

The configuration used is:

```yaml
kiss_icp_node:
  ros__parameters:
    data:
      deskew: False
      max_range: 100.0
      min_range: 0.0
    mapping:
      max_points_per_voxel: 20
    adaptive_threshold:
      initial_threshold: 2.0
      min_motion_th: 0.1
    registration:
      max_num_iterations: 500
      convergence_criterion: 0.0001
      max_num_threads: 0
```

### Parameter description

| Parameter | Value | Description |
|---|---:|---|
| `deskew` | False | Motion deskewing is disabled. |
| `max_range` | 100.0 m | Maximum point distance accepted by the configuration. |
| `min_range` | 0.0 m | Minimum point distance accepted by the configuration. |
| `max_points_per_voxel` | 20 | Maximum number of points retained per voxel in the mapping process. |
| `initial_threshold` | 2.0 | Initial adaptive threshold. |
| `min_motion_th` | 0.1 | Minimum motion threshold. |
| `max_num_iterations` | 500 | Maximum registration iterations. |
| `convergence_criterion` | 0.0001 | Registration convergence criterion. |
| `max_num_threads` | 0 | Allows the implementation to determine the number of processing threads. |

This configuration is treated as the baseline and is kept unchanged for the subsequent reconstruction and evaluation stages.

## 4. Odometry Output

The resulting odometry data is stored in a separate MCAP file:

```text
classroom02_baseline/
└── odometry/
    └── 0_odometry_2026_12_02-22_36_29.mcap
```

The output topic is:

- **Topic:** `/kiss/odometry`
- **Message type:** `nav_msgs/msg/Odometry`
- **Header frame:** `odom_lidar`
- **Child frame:** `velodyne`
- **Number of odometry messages:** 3,217

Each odometry message contains the estimated sensor pose, represented by translation and rotation.

The transformation from the LiDAR coordinate frame to the odometry frame is expressed as:

\[
p_{odom}=R_{odom\leftarrow velodyne}p_{velodyne}
+t_{odom\leftarrow velodyne}
\]

where:

- \(p_{velodyne}\) is a point in the sensor coordinate frame.
- \(R\) is the estimated rotation matrix.
- \(t\) is the estimated translation vector.
- \(p_{odom}\) is the transformed point in the odometry coordinate frame.

These transformations are subsequently used to reconstruct the global point cloud.

## 5. Timestamp Matching

The recorded dataset contains 3,442 point cloud messages, while the resulting odometry bag contains 3,217 odometry messages.

For reconstruction, point cloud frames are associated with odometry poses using exact timestamp matching. No timestamp interpolation is applied.

| Data | Number of messages |
|---|---:|
| Original point cloud frames | 3,442 |
| Odometry poses | 3,217 |
| Difference | 225 |

The difference represents approximately 6.54% of the original point cloud frame count.

Consequently, only point cloud frames with matching odometry timestamps are used in the baseline reconstruction.

## 6. Trajectory Analysis

The estimated trajectory was inspected to assess its continuity and geometric plausibility.

### Trajectory statistics

| Metric | Result |
|---|---:|
| Number of poses | 3,217 |
| Total trajectory length | 69.46 m |
| Start-to-end displacement | 0.04 m |
| X coordinate range | -8.18 to 0.08 m |
| Y coordinate range | -2.08 to 2.50 m |
| Z coordinate range | -0.08 to 0.19 m |

The estimated trajectory exhibits the following characteristics:

- The trajectory is visually connected.
- The overall path is consistent with the expected indoor sensor movement.
- No clearly unreasonable directional changes were observed during visual inspection.
- Small and relatively smooth zigzag variations are present along the trajectory.

The small start-to-end displacement indicates that the estimated final position is close to the initial position. However, this value alone does not establish trajectory accuracy or prove that accumulated drift is negligible.

## 7. Limitations

Several limitations must be considered when interpreting the odometry results:

1. **No ground truth:** The experiment does not use an external reference trajectory. Therefore, absolute trajectory accuracy and Absolute Trajectory Error (ATE) cannot be established.
2. **No motion deskewing:** Deskewing is disabled in the baseline configuration. Motion during an individual LiDAR scan may therefore affect point cloud consistency.
3. **Manual sensor movement:** The sensor is mounted on a trolley and moved manually. Variations in movement and sensor orientation may influence registration.
4. **Incomplete timestamp correspondence:** Not all recorded point cloud frames have a corresponding odometry pose. Reconstruction is restricted to exactly matched timestamps.

These limitations are documented to distinguish the observed results from claims that would require independent accuracy measurements.

## 8. Summary

KISS-ICP successfully produced 3,217 odometry poses from the recorded indoor classroom dataset. The estimated trajectory is continuous and visually plausible for the observed sensor movement.

The resulting odometry provides the pose estimates required for global point cloud reconstruction. Nevertheless, because no ground truth is available, the trajectory is evaluated in terms of internal consistency and geometric plausibility rather than absolute positioning accuracy.