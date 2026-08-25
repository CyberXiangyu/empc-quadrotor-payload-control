# EMPC-Based Flight Control & Collision-Free Path Planning for Quadrotors with Unbalanced Payload

<div align="center">
  <a href="https://www.youtube.com/watch?v=LFpni0FNVJs" target="_blank">
    <img src="https://img.youtube.com/vi/LFpni0FNVJs/maxresdefault.jpg" width="85%" alt="Hardware Flight Experiment Demo" />
  </a>
  <p><em>Click the image above to watch the full experimental flight test video on YouTube.</em></p>
</div>

[![Paper](https://img.shields.io/badge/IEEE-Paper_11030654-00629B.svg)](https://ieeexplore.ieee.org/document/11030654)
[![Video](https://img.shields.io/badge/YouTube-Experiment_Video-FF0000.svg?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=LFpni0FNVJs)
[![Platform](https://img.shields.io/badge/Hardware-Quanser_QDrone_|_OptiTrack-brightgreen.svg)]()
[![MATLAB/Simulink](https://img.shields.io/badge/MATLAB-R2022b%2B-ED8B00.svg?logo=mathworks&logoColor=white)]()

Official repository and experimental artifact for the paper:  
> **"EMPC-Based Flight Control and Collision-Free Path Planning for a Quadrotor With Unbalanced Payload"**  
> *Xiangyu Zhang, Yi Wang, Bingxian Mu, and Se Young Yoon* — IEEE.

---

## 📌 Project Overview

Autonomous quadrotor flight under **unbalanced external payloads** and sudden mass offset presents significant challenges to standard flight controllers. This project presents:
1. **Explicit Model Predictive Control (EMPC):** Pre-computes the optimal control laws offline via multiparametric programming, enabling fast real-time execution without online optimization bottlenecks.
2. **Integral Sliding Mode Control (ISMC):** Integrates an auxiliary robust control law to compensate for parameter uncertainties, mass imbalance, and payload disturbances.
3. **Collision-Free 3D Path Planning:** Combines **Batch Informed Trees (BIT\*)** and **minimum-snap trajectory generation** for obstacle avoidance.
4. **Hardware Validation:** Full real-time validation conducted on a **Quanser QDrone** inside an OptiTrack motion capture environment.

---

## 🏗️ Control Architecture
