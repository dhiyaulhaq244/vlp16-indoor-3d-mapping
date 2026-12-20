# 01. Project Overview

## 1.1 Background

Light Detection and Ranging (LiDAR) is a sensing technology that measures distances using laser pulses to generate spatial information about the surrounding environment. In robotics, LiDAR sensors are widely used for localization, mapping, and environmental perception.

Three-dimensional LiDAR sensors can capture the geometric structure of indoor environments, including floors, walls, furniture, and other objects. However, reconstructing an indoor environment using a moving LiDAR sensor involves several challenges, such as sensor motion, measurement noise, geometric ambiguity, and the accumulation of odometry errors.

This project explores the use of the Velodyne VLP-16, a 16-channel 3D LiDAR sensor, for indoor odometry estimation and three-dimensional point cloud reconstruction.

KISS-ICP is employed to estimate the sensor trajectory using sequential LiDAR measurements. The estimated poses are then used to transform individual point clouds into a common global coordinate frame.

A classroom environment is selected as the experimental target because it contains a combination of large planar structures, such as floors and walls, as well as smaller objects, including desks and chairs.

## 1.2 Project Objectives

The main objectives are:

1. To acquire indoor 3D point cloud data using the Velodyne VLP-16.
2. To estimate the LiDAR trajectory using KISS-ICP without additional wheel odometry or IMU measurements.
3. To reconstruct a global 3D point cloud from sequential LiDAR scans.
4. To extract the target classroom region from the reconstructed global map.
5. To evaluate the geometric characteristics of the resulting map using point cloud analysis and RANSAC plane segmentation.
6. To document the technical process, experimental results, and limitations of LiDAR-only indoor mapping.

## 1.3 Research Questions

This project addresses the following technical questions:

- Can a 16-channel LiDAR sensor reconstruct the main geometric structures of an indoor classroom?
- Can KISS-ICP estimate a usable sensor trajectory from LiDAR measurements alone?
- To what extent can the reconstructed point cloud represent floors, walls, and indoor furniture?
- What geometric characteristics and limitations can be identified from the resulting 3D map?

These questions are investigated through experimental observations and point cloud analysis. The project does not claim absolute localization or mapping accuracy because an independent ground-truth reference is not available.

## 1.4 Project Scope

The project focuses on LiDAR-only indoor mapping using a single Velodyne VLP-16 sensor.

The experimental scope includes:

- Indoor data acquisition in a classroom environment.
- Sequential point cloud processing using ROS 2.
- LiDAR odometry estimation using KISS-ICP.
- Global point cloud reconstruction using estimated odometry.
- Range-based point cloud filtering.
- Spatial extraction of the classroom region.
- Geometric evaluation of dominant planar surfaces.

The following are outside the primary scope:

- Sensor fusion with cameras, IMUs, or wheel encoders.
- Ground-truth trajectory comparison.
- Absolute mapping accuracy certification.
- Semantic segmentation of individual furniture objects.
- Real-time autonomous navigation.

## 1.5 Experimental Approach

The overall workflow consists of the following stages:

1. **Data acquisition:** Recording LiDAR packets and point cloud measurements in the classroom.
2. **Odometry estimation:** Processing sequential point clouds with KISS-ICP to estimate sensor poses.
3. **Global reconstruction:** Transforming individual scans into the global coordinate frame using the estimated poses.
4. **Point cloud filtering:** Applying range filtering and voxel downsampling to obtain a more manageable representation.
5. **Classroom extraction:** Selecting the spatial region corresponding to the target classroom.
6. **Geometric evaluation:** Analyzing the reconstructed floor and dominant planar surfaces using RANSAC.
7. **Documentation:** Recording the results, observations, and limitations.

## 1.6 Experimental Principles

The project follows several principles to maintain experimental traceability:

- The original recorded dataset is preserved.
- The baseline KISS-ICP configuration is retained as the reference processing configuration.
- Intermediate reconstruction results are preserved rather than overwritten.
- Filtering and cropping operations are documented separately.
- Quantitative observations are distinguished from visual interpretations.
- Limitations are explicitly reported, especially the absence of ground-truth measurements.

## 1.7 Expected Outcomes

The expected outcome is a three-dimensional point cloud representing the main geometric structures of the classroom.

The resulting map is intended to demonstrate the practical capabilities and limitations of a 16-channel LiDAR sensor for indoor 3D reconstruction using LiDAR-only odometry.

The project also provides a documented processing workflow that can serve as a foundation for future experiments involving improved odometry, sensor calibration, mapping evaluation, and multi-sensor perception.

---

**Document:** 01 - Project Overview  
**Project:** LiDAR-Based Indoor 3D Mapping Using Velodyne VLP-16 and KISS-ICP  
**Status:** Completed initial project definition