# 03. Data Acquisition

## 3.1 Experimental Environment

The data acquisition experiment was conducted in an indoor classroom environment on November 27, 2026.

The Velodyne VLP-16 sensor was mounted on a tripod positioned on a manually pushed trolley. The trolley carried the equipment required for data acquisition, including the laptop and supporting cables.

The sensor was manually moved throughout the classroom to obtain point cloud measurements from different positions and viewing directions.

The operator moved in a crouched position during the experiment to reduce potential obstruction of the LiDAR field of view.

The target environment contained several geometric structures, including:

- Floor and wall surfaces.
- Desks and chairs.
- A rear window with visible objects beyond the classroom boundary.
- A small side window facing an adjacent room.

These environmental characteristics provided a combination of planar surfaces and indoor objects for evaluating the reconstructed point cloud.

## 3.2 Data Recording Configuration

The VLP-16 was operated at a rotation speed of 600 RPM, corresponding to approximately 10 revolutions per second.

The LiDAR data was received through an Ethernet connection and recorded using ROS 2.

The recorded dataset was stored in MCAP format.

### Recording Parameters

| Parameter | Value |
|---|---|
| Recording date | November 27, 2026 |
| Sensor | Velodyne VLP-16 |
| Rotation speed | 600 RPM |
| Nominal scan frequency | 10 Hz |
| Recording format | MCAP |
| Dataset size | Approximately 2.4 GiB |
| Recording duration | 347.0918 seconds |
| Start time | 13:45:58.897 |
| End time | 13:51:45.989 |

### Recorded ROS 2 Topics

Two primary topics were recorded:

| Topic | Message Type | Number of Messages |
|---|---|---:|
| `/velodyne_packets` | `velodyne_msgs/msg/VelodyneScan` | 3,442 |
| `/velodyne_points` | `sensor_msgs/msg/PointCloud2` | 3,442 |

The packet topic contains the LiDAR measurement packets, while the point cloud topic contains the processed three-dimensional point data.

Both topics contained 3,442 recorded messages.

## 3.3 Point Cloud Data Characteristics

The `/velodyne_points` topic publishes point cloud measurements using the ROS 2 `sensor_msgs/msg/PointCloud2` message format.

The inspected point cloud structure contained the following characteristics:

| Parameter | Value |
|---|---|
| Message type | `sensor_msgs/msg/PointCloud2` |
| Frame ID | `velodyne` |
| Width | 16 |
| Height | 1,824 |
| Points per typical frame | 29,184 |
| Point step | 22 bytes |

The point cloud contained the following fields:

| Field | Data Type | Offset |
|---|---|---:|
| `x` | Float32 | 0 |
| `y` | Float32 | 4 |
| `z` | Float32 | 8 |
| `intensity` | Float32 | 12 |
| `ring` | UInt16 | 16 |
| `time` | Float32 | 18 |

The spatial coordinates (`x`, `y`, and `z`) describe the measured position of each point relative to the LiDAR coordinate frame.

The `intensity` field represents the return intensity, while `ring` identifies the laser channel associated with a measurement. The `time` field provides point-level timing information within a scan.

The typical frame contains 29,184 points, corresponding to 16 columns and 1,824 rows in the organized point cloud representation.

## 3.4 Initial Dataset Inspection

Before odometry processing, the recorded dataset was inspected to verify its basic characteristics and availability.

The inspection confirmed:

- The MCAP file could be read successfully.
- Both primary LiDAR topics were present.
- The recorded duration was approximately 5 minutes and 47 seconds.
- The point cloud data contained spatial coordinates and additional measurement fields.
- The point cloud was published using the `velodyne` coordinate frame.

During inspection, one laser channel appeared to have no corresponding points in the organized point cloud data. This observation was recorded for reference, but the physical cause was not independently verified.

A small number of frames also contained fewer points than the typical frame size. Specifically, 262 frames contained 29,152 points instead of 29,184 points. This variation was documented as an observed characteristic of the dataset.

## 3.5 Dataset Preservation

The original MCAP recording was preserved as the primary source dataset for subsequent processing.

The raw recording was not modified during point cloud reconstruction or geometric evaluation.

All subsequent processing stages used separate output files and directories to maintain the distinction between:

1. Original sensor recordings.
2. Odometry processing results.
3. Global point cloud reconstruction.
4. Range-filtered reconstruction.
5. Extracted classroom point cloud.

This separation helps maintain experimental traceability and allows intermediate results to be inspected independently.

## 3.6 Data Acquisition Summary

The experiment produced a dataset containing 3,442 LiDAR packet messages and 3,442 point cloud messages over approximately 347.09 seconds.

The recorded point cloud data provided the input for subsequent KISS-ICP odometry estimation and global 3D reconstruction.

The dataset was considered suitable for proceeding to the offline processing stage, subject to the limitations identified during initial inspection.

---

**Document:** 03 - Data Acquisition  
**Recording date:** November 27, 2026  
**Sensor:** Velodyne VLP-16  
**Data format:** MCAP  
**Status:** Data acquisition and initial inspection documented