# 02. Hardware and Setup

## 2.1 Hardware Configuration

The experimental system consists of a Velodyne VLP-16 3D LiDAR sensor and a laptop used for data acquisition, odometry processing, and point cloud reconstruction.

### 2.1.1 LiDAR Sensor

The primary sensing device is the Velodyne VLP-16, a 16-channel 3D LiDAR sensor.

| Parameter | Configuration |
|---|---|
| Sensor model | Velodyne VLP-16 |
| Number of channels | 16 |
| Rotation speed | 600 RPM |
| Nominal scan frequency | 10 Hz |
| Communication interface | Ethernet |
| Point cloud frame | `velodyne` |
| Data type | 3D Point Cloud |

The sensor was configured to operate at a rotation speed of 600 RPM, corresponding to approximately 10 revolutions per second.

One laser channel appeared to be inactive during preliminary point cloud inspection. This observation was recorded as a hardware-related limitation, although the exact cause was not independently verified.

### 2.1.2 Computing Platform

A Lenovo IdeaPad 5 14ABA7 laptop was used as the main computing platform.

| Component | Specification |
|---|---|
| Laptop | Lenovo IdeaPad 5 14ABA7 |
| Processor | AMD Ryzen 5 5625U |
| Memory | 16 GB RAM |
| Storage | 512 GB NVMe SSD |
| Operating system | Ubuntu 26.04.1 |

The laptop handled LiDAR communication, ROS 2 execution, data recording, odometry estimation, and offline point cloud processing.

### 2.1.3 Sensor Mounting and Movement

The VLP-16 was mounted on a tripod placed on a manually pushed trolley.

The trolley carried the sensor and computing equipment required during data acquisition. The sensor was positioned to maintain an unobstructed field of view as much as possible.

The trolley was manually moved throughout the classroom to collect measurements from different viewpoints.

No wheel encoders, IMU, or external positioning system were used for odometry estimation.

## 2.2 Network Configuration

The VLP-16 communicates with the laptop through an Ethernet connection.

The sensor and laptop were configured within the same local network.

| Parameter | Configuration |
|---|---|
| Communication | Ethernet |
| Sensor IP | `192.168.1.201` |
| Sensor data port | `2368` |
| Host Ethernet IP | `192.168.1.10` |
| Data transport | UDP |

The Ethernet connection was used to receive LiDAR packet data from the sensor.

*Note: The IP addresses above describe the experimental setup and may need to be changed when reproducing the experiment on another network.*

## 2.3 Software Environment

The following software environment was used throughout the project.

| Software | Version / Configuration |
|---|---|
| Operating system | Ubuntu 26.04.1 |
| ROS 2 | Lyrical |
| Middleware | Fast DDS (`rmw_fastrtps_cpp`) |
| LiDAR driver | ROS 2 Velodyne driver |
| Odometry framework | KISS-ICP |
| Visualization | RViz2 |
| Point cloud processing | Open3D 0.20.0 |
| Programming language | Python |
| Numerical processing | NumPy 2.5.5 |

The ROS 2 environment was used for sensor communication, point cloud publishing, data recording, and KISS-ICP execution.

Python and Open3D were used for offline point cloud reconstruction, filtering, extraction, and geometric evaluation.

## 2.4 ROS 2 Workspace

Two separate ROS 2 workspaces were used during development.

| Workspace | Purpose |
|---|---|
| `~/vlp16_project/ros_ws` | LiDAR driver and project-related ROS 2 packages |
| `~/kiss_ws` | KISS-ICP development and execution |

The separation allowed the LiDAR driver and odometry framework to be managed independently.

## 2.5 Coordinate Frames

The point cloud data was published using the `velodyne` frame.

KISS-ICP generated odometry estimates in the `odom_lidar` frame.

The estimated transformation was used to convert individual LiDAR measurements into the global odometry coordinate frame:

\[
\mathbf{p}_{odom} =
\mathbf{R}_{odom \leftarrow velodyne}
\mathbf{p}_{velodyne}
+
\mathbf{t}_{odom \leftarrow velodyne}
\]

where:

- \(\mathbf{p}_{velodyne}\) represents a point in the LiDAR coordinate frame.
- \(\mathbf{R}\) represents the estimated rotation matrix.
- \(\mathbf{t}\) represents the estimated translation vector.
- \(\mathbf{p}_{odom}\) represents the transformed point in the global odometry frame.

This transformation is the basis of the global point cloud reconstruction process.

## 2.6 Development Environment

The project uses Python for offline data analysis and point cloud processing.

A dedicated Python virtual environment was maintained in the baseline results directory to manage the required libraries independently of the system Python installation.

The main Python libraries include:

- Open3D for point cloud processing and visualization.
- NumPy for numerical computation.
- SciPy for scientific computing.
- Pandas for structured data analysis.
- Matplotlib for data visualization.
- rosbags for ROS bag and MCAP data handling.

---

**Document:** 02 - Hardware and Setup  
**Project:** LiDAR-Based Indoor 3D Mapping Using Velodyne VLP-16 and KISS-ICP  
**Status:** Initial hardware and software configuration documented