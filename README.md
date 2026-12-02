# 3D LiDAR Odometry: From Sensor Experiments to Husky UGV Benchmarking

## Introduction

This project documents my work with 3D LiDAR odometry, from acquiring point-cloud data with a physical sensor to evaluating odometry accuracy in simulation. I wanted to understand how different algorithms use LiDAR and inertial measurements, how their setup changes with the sensor, and how to assess the quality of the estimated trajectory rather than relying only on a convincing map in RViz.

I began with sensor integration in ROS 2, then explored DLIO, KISS-ICP, and Point-LIO using recorded robot data and a handheld LiDAR. Building on that experience, I tested FAST-LIO2 on a simulated Clearpath Husky UGV driving across uneven terrain. The final stage was a quantitative evaluation against Gazebo ground truth, using stationary and driving scenarios.

<p align="center">
  <img src="docs/images/fast_lio2_map.png" alt="3D point-cloud map of the simulated quarry terrain" width="80%">
</p>
<p align="center"><em>3D point-cloud map produced during the FAST-LIO2 Husky simulation.</em></p>

## Table of Contents

- [Why 3D Odometry?](#why-3d-odometry)
- [Odometry Algorithms Explored](#odometry-algorithms-explored)
- [Sensor Setup and Point-Cloud Acquisition](#sensor-setup-and-point-cloud-acquisition)
- [Experiments with Recorded Robot Data](#experiments-with-recorded-robot-data)
  - [DLIO with the Hound Dataset](#dlio-with-the-hound-dataset)
  - [KISS-ICP with the Hound Dataset](#kiss-icp-with-the-hound-dataset)
- [Point-LIO with a Handheld Unitree L1](#point-lio-with-a-handheld-unitree-l1)
- [From Sensor Experiments to Husky Simulation](#from-sensor-experiments-to-husky-simulation)
- [Husky Simulation Setup](#husky-simulation-setup)
- [Benchmark Scenarios](#benchmark-scenarios)
- [Evaluation Method](#evaluation-method)
- [Benchmark Results](#benchmark-results)
  - [Trajectory Accuracy](#trajectory-accuracy)
  - [Position Error by Axis](#position-error-by-axis)
  - [Orientation Error by Axis](#orientation-error-by-axis)
- [Limitations and Next Steps](#limitations-and-next-steps)
- [Conclusion](#conclusion)
- [References](#references)
- [About the Author](#about-the-author)
- [License](#license)


## Why 3D Odometry?

Planar odometry estimates a robot's position and heading in two dimensions, which is often sufficient for navigation on approximately flat ground. On uneven terrain, however, the robot also changes height, roll, and pitch. Describing this motion requires a six-degree-of-freedom (6-DoF) pose, consisting of three position coordinates and three orientation degrees of freedom.

LiDAR odometry estimates motion by registering measurements of the surrounding environment. When inertial measurements are available, they can support motion prediction and help account for movement during data acquisition. This combination is useful for a ground robot operating on slopes or irregular surfaces, although the estimated pose can still accumulate drift. A reliable 3D pose also provides a foundation for later tasks such as elevation mapping and terrain-aware navigation.

## Odometry Algorithms Explored

Before evaluating an algorithm on the Husky, I worked with three established methods on real sensor data. I also studied FAST-LIO2 and used it for the final simulation benchmark. The goal was to understand their main processing approaches and practical requirements, not to claim that one method is universally better than the others.

| Algorithm | Sensor inputs | Main approach | Practical consideration |
|---|---|---|---|
| **DLIO** | LiDAR and IMU | Continuous-time motion correction followed by scan-to-map registration using GICP | Depends on suitable IMU calibration and scan timing |
| **KISS-ICP** | LiDAR | Motion prediction, adaptive correspondence thresholds, and point-to-point ICP | Simple LiDAR-only baseline without IMU fusion |
| **Point-LIO** | LiDAR and IMU | Point-wise LiDAR-inertial state estimation | Sensitive to measurement timing and sensor calibration |
| **FAST-LIO2** | LiDAR and IMU | Direct point-to-map updates with an iterated error-state Kalman filter and incremental k-d tree | Selected for the Husky simulation benchmark |

These methods were demonstrated with different data sources and sensor setups. The work described below is therefore an exploration of their operation and integration requirements, **not a controlled accuracy comparison between all four algorithms**.

## Sensor Setup and Point-Cloud Acquisition

My first step was to bring up the Unitree L1 LiDAR in ROS 2 and verify that the incoming point cloud could be visualized correctly. This involved checking the driver output, coordinate frames, and sensor data before attempting odometry estimation.

This initial work matters because an odometry algorithm can produce a trajectory even when the underlying input is poorly configured. For LiDAR-inertial methods in particular, sensor extrinsics and the relative timing of LiDAR and IMU measurements need attention before the trajectory can be interpreted with confidence.

<p align="center">
  <img src="docs/images/sensor_integration_unitree_l1.png" alt="Unitree L1 sensor setup and ROS 2 point-cloud visualization in the laboratory" width="75%">
</p>
<p align="center"><em>Unitree L1 sensor setup, ROS 2 data acquisition, and point-cloud visualization in the laboratory.</em></p>

## Experiments with Recorded Robot Data

Once I had a better understanding of the sensor data, I used recorded measurements to examine two odometry pipelines. Rosbag playback made it possible to repeat the same input sequence while checking the estimated trajectory and map output. For these experiments, I used a dataset from the Hound quadruped equipped with a Velodyne VLP-16 LiDAR.

### DLIO with the Hound Dataset

DLIO combines IMU-based motion estimation with scan registration. Its motion-compensation approach is intended to reduce distortion introduced while a LiDAR scan is being collected. I used the recorded Hound data to inspect the registered point clouds, the resulting map, and the estimated trajectory.

<p align="center">
  <img src="docs/images/dlio_hound_vlp16.png" alt="DLIO odometry and map visualization with recorded Hound VLP-16 data" width="75%">
</p>
<p align="center"><em>DLIO odometry and point-cloud registration using recorded Hound data from a Velodyne VLP-16.</em></p>

### KISS-ICP with the Hound Dataset

I then tested KISS-ICP on recorded data from the same platform. Unlike DLIO, KISS-ICP estimates motion from LiDAR measurements alone. It uses a motion prediction to initialize registration, searches for correspondences in a local map, and refines the pose using point-to-point ICP.

This provided a useful contrast with the LiDAR-inertial approach because it allowed me to examine a registration pipeline that does not require IMU input. The output shows the estimated motion and the accumulated local point-cloud map.

<p align="center">
  <img src="docs/images/kiss_icp_hound_vlp16.png" alt="KISS-ICP LiDAR-only odometry with recorded Hound VLP-16 data" width="75%">
</p>
<p align="center"><em>KISS-ICP trajectory and point-cloud map from recorded Hound VLP-16 measurements.</em></p>

## Point-LIO with a Handheld Unitree L1

In a separate laboratory experiment, I tested Point-LIO using a handheld Unitree L1 LiDAR. This setup let me observe the response of the odometry pipeline as the sensor moved through the room, without first integrating it onto a mobile robot.

Point-LIO processes LiDAR measurements at the point level and incorporates IMU information for high-bandwidth state estimation. In this experiment, I focused on obtaining valid sensor data, configuring the pipeline for the L1, and observing the estimated motion and registered point clouds in RViz.

<p align="center">
  <img src="docs/images/point_lio_unitree_l1.png" alt="Point-LIO running with a handheld Unitree L1 in the laboratory" width="75%">
</p>
<p align="center"><em>Point-LIO with the handheld Unitree L1, showing live sensor data and registered point clouds.</em></p>

## From Sensor Experiments to Husky Simulation

The next step was to move from observing odometry on real sensor data to evaluating it against a known reference. Simulation is useful here because the robot follows a repeatable scenario while Gazebo provides an independent ground-truth trajectory.

I selected FAST-LIO2 for this stage and ran it with a simulated Clearpath Husky on unstructured terrain. The environment includes changes in elevation and direction, allowing me to inspect the estimated 6-DoF motion while the robot drives and the point-cloud map develops. The purpose of this stage was to test one chosen pipeline under controlled conditions, rather than to rank all four algorithms.

<p align="center">
  <img src="docs/images/fastlio2_husky.png" alt="Husky UGV simulation with FAST-LIO2 odometry and point-cloud mapping" width="75%">
</p>
<p align="center"><em>FAST-LIO2 operating on the simulated Husky in uneven terrain.</em></p>

## Husky Simulation Setup

The experiments used ROS 2 Humble, Gazebo Fortress, and RViz2. The simulated robot carried a 3D LiDAR and IMU, while Gazebo supplied a separate reference pose for evaluation.

| Component | Configuration |
|---|---|
| Robot | Simulated Clearpath Husky UGV |
| Simulation | Gazebo Fortress with ROS 2 Humble |
| 3D LiDAR | 32 vertical channels, 1,024 horizontal samples per scan, 10 Hz; `/points` |
| IMU | Approximately 100 Hz; `/imu/out` |
| Ground truth | Gazebo reference odometry; `/ground_truth/odom_raw` |
| Evaluation | Recorded ROS 2 data in MCAP format; trajectory analysis with [evo](https://github.com/MichaelGrupp/evo) |

The simulated LiDAR message contains position, intensity, and ring fields but no individual point timestamps. As a result, this configuration does not provide the timing information needed to evaluate within-scan deskewing. That limitation is important when interpreting the results, especially for faster motion.

## Benchmark Scenarios

I designed two scenarios to examine different aspects of FAST-LIO2 performance. The stationary test checks whether the estimate changes when the robot is not moving. The driving test examines how errors develop along a longer route with turns and elevation changes.

| Scenario | What it tests | Duration | Ground-truth distance |
|---|---|---:|---:|
| **T01: Stationary** | Stability of the pose estimate while the robot remains still | 78.3 s | 0.000 m |
| **T02: Driving** | Estimated trajectory over an uneven route with turns | 1,266.8 s | 862.4 m |

Each scenario was processed with a fresh estimator initialization. Gazebo ground truth was kept separate from the odometry algorithm and used only to evaluate the resulting trajectories. Neither test included loop-closure correction.

## Evaluation Method

I compared the estimated pose with the corresponding Gazebo pose after associating samples by timestamp. Both trajectories were aligned at their initial matched poses. I did not apply global best-fit alignment or scale correction, so the subsequent differences remained visible instead of being reduced by a trajectory-wide adjustment.

The main metric is **Absolute Pose Error (APE)**, reported as root mean square error (RMSE) for translation and orientation. I also examined the position and orientation errors separately by axis to understand where the disagreement came from. For the driving run, a segment-based relative drift measure provides an additional view of local trajectory consistency over 100 m intervals.

## Benchmark Results

| Metric | **T01: Stationary** | **T02: Driving** |
|---|---:|---:|
| Ground-truth path length | 0.000 m | 862.4 m |
| Translation APE RMSE | **0.0139 m** | **0.301 m** |
| Orientation APE RMSE | **0.024°** | **0.180°** |
| Final position error | 0.016 m | Approximately 0.107 m |
| Relative translational drift over 100 m segments | Not applicable | Approximately 0.09% |

### Trajectory Accuracy

The T02 trajectory remains close to the ground-truth path throughout the drive. The position error is not constant, however: it increases in some parts of the route and reaches roughly half a metre before decreasing again. This is visible in the origin-aligned APE plot, where the trajectory is colored by translation error.

<p align="center">
  <img src="docs/images/t02_position_ape_map.png" alt="T02 trajectory colored by translation absolute pose error" width="65%">
</p>
<p align="center"><em>T02 trajectory colored by translation APE, after initial-pose alignment.</em></p>

### Position Error by Axis

Separating the translation error into X, Y, and Z components reveals that the vertical component is the largest contributor for much of the drive. The Z error increases through the middle of the route and then decreases toward the end. This is useful information for an uneven-terrain application because vertical accuracy matters when the pose estimate is later used with 3D terrain representations.

<p align="center">
  <img src="docs/images/t02_position_components.png" alt="T02 X Y and Z position error components" width="85%">
</p>
<p align="center"><em>T02 position error components. The vertical error is especially noticeable in the middle of the route.</em></p>

### Orientation Error by Axis

The orientation plot shows variation in roll, pitch, and yaw error along the route. Roll and pitch generally show larger excursions than yaw, with some peaks approaching a few tenths of a degree. Reporting these components separately is more informative than a single orientation RMSE when evaluating motion over uneven ground.

<p align="center">
  <img src="docs/images/t02_orientation_components.png" alt="T02 roll pitch and yaw error components" width="85%">
</p>
<p align="center"><em>T02 relative orientation error components for roll, pitch, and yaw.</em></p>

### What the Numbers Mean

In the stationary test, the estimated position ends about **1.6 cm** away from the reference after 78.3 seconds. This is the final error, not the maximum error reached during the test.

For T02, the translation APE RMSE is **0.301 m** over a ground-truth travel distance of **862.4 m**. The final position error is smaller than the RMSE because the trajectory error changes over time; a small endpoint error does not mean that the entire path was equally accurate. The approximate **0.09%** relative translational drift describes the evaluated 100 m segments of this run. Since these segments overlap, it should not be treated as a statistic from independent trials.

<p align="center">
  <img src="docs/images/fastlio2_quarry_map.png" alt="Height-colored accumulated FAST-LIO2 point-cloud map of the simulated quarry" width="80%">
</p>
<p align="center"><em>Accumulated 3D point-cloud map from the driving scenario. It shows reconstructed geometry, not a completed traversability map.</em></p>

## Limitations and Next Steps

These results describe a **simulation benchmark of FAST-LIO2**, not a head-to-head benchmark of all four algorithms and not a validation on a physical Husky. The simulated LiDAR also lacks per-point timestamps, so the test does not characterize the quality of scan deskewing under rapid motion. Finally, there is one run per scenario, meaning the results are informative for these datasets but do not establish performance across different routes, sensor noise conditions, or speeds.

The next steps would be to repeat the driving tests with additional trajectories and speeds, include point timestamps where supported, and evaluate DLIO, KISS-ICP, and Point-LIO on the same recorded inputs. That would make it possible to compare the methods under matched conditions rather than relying on demonstrations from different platforms.

## Conclusion

This work covers the experimental steps involved in bringing 3D LiDAR odometry into a robotics workflow: acquiring sensor data, understanding the processing approaches of several algorithms, running them on recorded and live measurements, and evaluating a selected method against ground truth in simulation.

The most useful outcome is not just the 3D map or a single accuracy number. It is the ability to connect sensor configuration, odometry behavior, trajectory visualization, and quantitative error analysis. Those are the skills I aimed to demonstrate through these experiments, and they provide a starting point for more extensive testing before physical deployment.

## References

1. **DLIO:** Chen *et al.*, *Direct LiDAR-Inertial Odometry*. [Paper](https://arxiv.org/abs/2203.03749) | [Code](https://github.com/vectr-ucla/direct_lidar_inertial_odometry)
2. **KISS-ICP:** Vizzo *et al.*, *In Defense of Point-to-Point ICP*. [Paper](https://arxiv.org/abs/2209.15397) | [Code](https://github.com/PRBonn/kiss-icp)
3. **Point-LIO:** *Robust High-Bandwidth LiDAR-Inertial Odometry*. [Paper](https://doi.org/10.1002/aisy.202200459) | [Code](https://github.com/hku-mars/Point-LIO)
4. **FAST-LIO2:** Xu *et al.*, *Fast Direct LiDAR-Inertial Odometry*. [Paper](https://doi.org/10.1109/TRO.2022.3141876) | [Code](https://github.com/hku-mars/FAST_LIO)
5. **evo:** Grupp, *Python package for the evaluation of odometry and SLAM*. [Repository](https://github.com/MichaelGrupp/evo)

## About the Author

**Saeed Abdollahi**, Robotics Software Engineer

My work focuses on robotics software for autonomous systems, including ROS 2, perception, state estimation, simulation, navigation, and control across wheeled and legged robotic platforms.

I am particularly interested in developing modular and reproducible robotics software that can transition from simulation to real hardware.

Based in Bolzano, Italy, and open to robotics engineering opportunities across Europe.

- 📫 Email: [saeed.abdollahi.t@gmail.com](mailto:saeed.abdollahi.t@gmail.com)
- 💼 LinkedIn: [saeed-abdollahi](https://www.linkedin.com/in/saeed-abdollahi-88467b17a)

## License

Unless otherwise stated, the original content of this repository is Copyright © 2026 Saeed Abdollahi. All rights reserved.

This repository is publicly available for portfolio, research demonstration, and technical documentation purposes. Reuse, modification, redistribution, or commercial use of the original project material requires prior permission.

Third-party software, models, assets, and trademarks remain subject to their respective licenses and ownership terms.
