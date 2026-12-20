# LiDAR-Based Indoor 3D Mapping Using Velodyne VLP-16 and KISS-ICP

A LiDAR-only indoor mapping project using the Velodyne VLP-16 3D LiDAR sensor, ROS 2, and KISS-ICP to estimate sensor motion and reconstruct a classroom environment as a 3D point cloud.

The project explores the capability of a 16-channel LiDAR sensor to capture indoor geometric structures, including floors, walls, desks, and chairs, without relying on external positioning systems, wheel odometry, or IMU measurements.

---

## 1. Project Overview

This project investigates LiDAR-based odometry estimation and 3D environment reconstruction in an indoor classroom environment.

The primary objectives are:

- To acquire 3D point cloud data using a Velodyne VLP-16 LiDAR sensor.
- To estimate sensor motion using KISS-ICP.
- To reconstruct a global 3D point cloud from sequential LiDAR measurements.
- To extract and visualize the classroom environment.
- To evaluate dominant geometric surfaces using planar segmentation.

The system uses LiDAR-only measurements for motion estimation and mapping. Individual point clouds are transformed into a global coordinate frame using the estimated odometry poses.

## 2. Project Documentation

Detailed technical documentation is available in the [`docs/`](docs/) directory.

| Document | Description |
|---|---|
| [01 - Project Overview](docs/01-project-overview.md) | Research background, objectives, and project scope |
| [02 - Hardware and Setup](docs/02-hardware-and-setup.md) | Hardware specifications, software environment, and sensor configuration |
| [03 - Data Acquisition](docs/03-data-acquisition.md) | Experimental setup and LiDAR data recording |
| [04 - Odometry Processing](docs/04-odometry-processing.md) | KISS-ICP configuration and odometry processing |
| [05 - Point Cloud Reconstruction](docs/05-point-cloud-reconstruction.md) | Global point cloud generation and classroom extraction |
| [06 - Geometric Evaluation](docs/06-geometric-evaluation.md) | Floor-plane analysis and dominant planar surface evaluation |
| [07 - Results and Limitations](docs/07-results-and-limitations.md) | Experimental results, observations, and limitations |

## 3. Hardware and Software

### 3.1 Hardware

| Component | Specification |
|---|---|
| LiDAR sensor | Velodyne VLP-16 |
| Number of laser channels | 16 |
| Nominal rotation frequency | 10 Hz (600 RPM) |
| Processing computer | Lenovo IdeaPad 5 14ABA7 |
| Processor | AMD Ryzen 5 5625U |
| Memory | 16 GB RAM |
| Storage | 512 GB NVMe SSD |
| Sensor mounting | Tripod |
| Mobility platform | Manually pushed trolley |

The LiDAR sensor was mounted on a tripod placed on a manually pushed trolley. The operator pushed the trolley while crouching to reduce potential sensor obstruction.

### 3.2 Software Environment

| Software | Version / Configuration |
|---|---|
| Operating system | Ubuntu 26.04.1 |
| ROS 2 | Lyrical |
| Middleware | Fast DDS (`rmw_fastrtps_cpp`) |
| Odometry framework | KISS-ICP |
| Visualization | RViz2 |
| Point cloud processing | Open3D 0.20.0 |
| Numerical processing | NumPy 2.5.5 |
| Scientific computing | SciPy 1.18.1 |
| Data analysis | Pandas, Matplotlib |
| ROS bag processing | rosbags |

## 4. Experimental Environment

The experiment was conducted in an indoor classroom environment containing:

- Floor and wall surfaces.
- Desks and chairs.
- Windows and openings.
- Adjacent indoor and outdoor structures visible through windows.

The LiDAR sensor was manually moved through the environment using a trolley.

No additional wheel encoders, IMU, GNSS, or external positioning systems were used.

Consequently, the estimated trajectory depends entirely on LiDAR-based odometry.

## 5. Data Acquisition

The classroom dataset was recorded on November 27, 2026.

### 5.1 Dataset Information

| Parameter | Value |
|---|---:|
| Sensor | Velodyne VLP-16 |
| Recording date | November 27, 2026 |
| Recording duration | 347.09 seconds |
| Recording format | MCAP |
| `/velodyne_packets` messages | 3,442 |
| `/velodyne_points` messages | 3,442 |
| Nominal sensor frequency | 10 Hz |
| Point cloud frame | `velodyne` |

The recorded dataset contains both raw LiDAR packet messages and organized point cloud messages.

### 5.2 Point Cloud Structure

The recorded point cloud uses the ROS 2 `PointCloud2` message format.

The point cloud contains the following fields:

- `x`, `y`, `z`: Cartesian coordinates.
- `intensity`: Laser return intensity.
- `ring`: Laser channel identifier.
- `time`: Point timing information.

The typical organized point cloud dimensions are:

- Width: 16
- Height: 1,824
- Points per frame: 29,184

The dataset was subsequently used as input for KISS-ICP odometry processing and global point cloud reconstruction.

## 6. Odometry Processing

KISS-ICP was used to estimate the LiDAR sensor trajectory from sequential point cloud measurements.

The algorithm estimates relative motion between consecutive point clouds and incrementally constructs an odometry trajectory.

### 6.1 Baseline Configuration

The baseline configuration used the following parameters:

| Parameter | Value |
|---|---:|
| Deskew | Disabled |
| Minimum range | 0 m |
| Maximum range | 100 m |
| Maximum points per voxel | 20 |
| Initial adaptive threshold | 2.0 |
| Minimum motion threshold | 0.1 |
| Maximum registration iterations | 500 |
| Convergence criterion | 0.0001 |

Deskew was disabled during baseline processing.

### 6.2 Odometry Results

| Parameter | Result |
|---|---:|
| Input point cloud frames | 3,442 |
| Output odometry poses | 3,217 |
| Missing pose correspondence | 225 frames |
| Estimated trajectory length | 69.46 m |
| Start-to-end displacement | 0.04 m |

The estimated trajectory length represents the accumulated movement along the estimated path, whereas the start-to-end displacement represents the distance between the initial and final estimated positions.

These two measurements describe different properties of the trajectory.

The trajectory was used as the reference transformation for subsequent point cloud reconstruction.

No independent ground-truth trajectory was available to establish absolute odometry accuracy.

## 7. 3D Point Cloud Reconstruction

The global point cloud was generated by transforming individual LiDAR point clouds into the estimated global coordinate frame.

### 7.1 Reconstruction Workflow

The reconstruction process consisted of:

1. Matching point cloud and odometry timestamps using exact timestamp correspondence.
2. Applying estimated rigid-body transformations to individual point clouds.
3. Combining transformed point clouds into a global map.
4. Applying voxel downsampling with a voxel size of 0.05 m.
5. Filtering the global point cloud using a 10 m sensor-range limit.
6. Extracting the classroom region from the range-filtered point cloud.

The final classroom map (V2) was obtained by cropping the range-filtered global point cloud. It is not an independent reconstruction from the original dataset.

### 7.2 Point Cloud Results

| Reconstruction stage | Number of points |
|---|---:|
| Baseline global map | 817,368 |
| Range-filtered global map (10 m) | 387,086 |
| Final classroom map (V2) | 355,115 |

The final classroom map retains approximately 91.74% of the points from the range-filtered global point cloud.

### 7.3 Classroom Dimensions

The estimated bounding-box dimensions of the final classroom map are:

| Axis | Extent |
|---|---:|
| X | 10.10 m |
| Y | 7.55 m |
| Z | 4.06 m |

These dimensions are derived from the reconstructed point cloud and should be interpreted as estimated geometric extents rather than surveyed room measurements.

### 7.4 Visual Reconstruction

The reconstructed point cloud visually represents the main classroom structures, including:

- Floor surfaces.
- Classroom walls.
- Desks and chairs.
- Rear window structures.
- Some environmental points visible through the windows.

The final reconstruction focuses on the classroom interior rather than surrounding environmental structures.

## 8. Results and Visualization

### 8.1 Final 3D Classroom Map

The final reconstructed point cloud represents the interior of a classroom, including the floor, walls, desks, chairs, and visible structures around the windows.

![Final Classroom 3D Map](assets/figures/classroom_final_map.png)

**Final point cloud specifications:**

- Point cloud: `classroom_only_v2_voxel_005m.ply`
- Number of points: 355,115
- Voxel size: 0.05 m
- Approximate room dimensions: 10.10 × 7.55 × 4.06 m

**Download:** [Final Classroom Point Cloud (.PLY)](results/pointclouds/classroom_only_v2_voxel_005m.ply)

### 8.2 Odometry Trajectory

**3D Trajectory**

![3D Odometry Trajectory](assets/figures/trajectory_3d.png)

**XY Trajectory**

![XY Odometry Trajectory](assets/figures/trajectory_xy.png)

**Trajectory Over Time**

![Trajectory Over Time](assets/figures/trajectory_time.png)

### 8.3 Geometric Evaluation

The reconstructed point cloud was evaluated using geometric analysis, including floor-plane fitting, residual analysis, and dominant plane detection.

Additional diagnostic visualizations:

| Visualization | File |
|---|---|
| Global XY extreme points | `extreme_global_xy.png` |
| Global XZ extreme points | `extreme_global_xz.png` |
| Sensor polar distribution | `extreme_sensor_polar.png` |

### 8.4 Data Files

- [Odometry Trajectory CSV](results/data/trajectory.csv)
- [Missing Frames CSV](results/data/missing_frames.csv)

For detailed experimental procedures, evaluation methods, and limitations, refer to the technical documentation in the `docs/` directory.

## 9. Limitations

Several limitations should be considered when interpreting the experimental results.

### 9.1 Odometry Limitations

- No independent ground-truth trajectory was available.
- The sensor was manually moved, potentially introducing motion irregularities.
- Deskew was disabled during baseline processing.
- The estimated trajectory may contain accumulated drift.

### 9.2 Sensor Limitations

- One laser channel appeared to have no corresponding points during inspection. Its hardware condition has not been independently verified.
- Glass surfaces may produce incomplete or inconsistent LiDAR returns.
- Objects outside the classroom may contribute additional points through windows.

### 9.3 Reconstruction Limitations

- No surveyed reference 3D model or independent room measurements were available.
- Some furniture surfaces overlap or merge in the reconstructed point cloud.
- The classroom extraction is based on geometric cropping of the global point cloud.
- The floor-plane residual analysis measures internal planar consistency, not absolute positional or dimensional accuracy.

Therefore, the results demonstrate the capability of LiDAR-based indoor reconstruction, but should not be interpreted as a certified measurement of absolute geometric accuracy.

## 10. Project Status and Future Work

### 10.1 Completed Work

The following project stages have been completed:

- VLP-16 sensor configuration and data acquisition.
- ROS 2 point cloud recording.
- Baseline KISS-ICP odometry processing.
- Global point cloud reconstruction.
- Range-based point cloud filtering.
- Classroom region extraction.
- Floor-plane detection and geometric evaluation.
- Technical documentation of the experimental workflow.

### 10.2 Potential Future Work

Further development may include:

- Improving point cloud visualization and presentation.
- Quantitative comparison with independently measured room dimensions.
- Evaluating alternative odometry configurations.
- Investigating the effects of deskew and motion compensation.
- Improving reproducibility through organized scripts and configuration files.
- Conducting additional experiments in different indoor environments.

These activities are potential future directions and are not claimed as completed experimental results.

## 11. Acknowledgements and References

This project uses open-source software and research contributions from the robotics and 3D computer vision communities.

### 11.1 KISS-ICP

Vizzo, I., et al. (2023). *KISS-ICP: In Defense of Point-to-Point ICP -- Simple, Accurate, and Robust Registration If Done the Right Way*. IEEE Robotics and Automation Letters, 8(2), 1029–1036.

- DOI: https://doi.org/10.1109/LRA.2023.3236571
- Repository: https://github.com/PRBonn/kiss-icp

### 11.2 Open3D

Zhou, Q.-Y., Park, J., and Koltun, V. (2018). *Open3D: A Modern Library for 3D Data Processing*.

- Documentation: https://www.open3d.org/docs/latest/introduction.html
- Repository: https://github.com/isl-org/Open3D

---

**Project Type:** Personal Engineering Project  
**Domain:** Robotics, LiDAR, SLAM, 3D Mapping, ROS 2  
**Sensor:** Velodyne VLP-16  
**Odometry Framework:** KISS-ICP  
**Mapping Approach:** LiDAR-only 3D point cloud reconstruction  
**Project Status:** Baseline reconstruction and initial geometric evaluation completed
