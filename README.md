# Edge-AI Graph Attention Policy (GAT-MAPPO) for Dynamic Aisle Congestion & Bottleneck Resolution in Automated High-Bay Warehouses

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1EezXH7MvOGzzmyI07bhxbUo9va4LewAj?usp=sharing)

**Author:** Archana Sankaralingam  
**Domain:** Multi-Agent Reinforcement Learning (MARL), Graph Attention Networks (GAT), Warehouse Robotics & Edge AI

---

## Overview

High-density automated warehouses operating under skewed demand distributions (e.g., 80/20 hot-spot picking profiles) frequently suffer from aisle gridlocks and throughput degradation when relying on static or centralized routing. While offline Mixed-Integer Linear Programming (MILP) and classical pathfinding serve as useful theoretical baselines, real-time dynamic congestion requires decentralized decision-making with low inference overhead.

This repository supports the working paper ***Edge-AI Graph Attention Policy (GAT-MAPPO) for Dynamic Aisle Congestion & Bottleneck Resolution in Automated High-Bay Warehouses***, which models dynamic aisle coordination as a Decentralized Partially Observable Markov Decision Process (Dec-POMDP) on top of the `rware-tiny-4ag-v2` benchmark environment.

---

## Key Contributions & Highlights

* **Dynamic Proximity Graph Communication:** Agents construct an edge-communication graph within a local radius (r_comm = 3.0 grid tiles) and aggregate neighbor representations via Graph Attention (GAT) layers, avoiding the O(N^2) overhead of fully connected messaging.
* **Skewed Demand & Reward Shaping:** Wraps `rware-tiny-4ag-v2` to simulate hot-spot demand concentration (skew_intensity = 0.8, hotspot_ratio = 0.2) and combines task delivery rewards with dense step-wise navigation shaping (R_t = R_env + R_shaped).
* **Benchmark & Edge Feasibility:** Evaluates baseline vs. GAT-MAPPO configurations across 50,000 training steps (reaching peak throughput spikes of 1.2 deliveries per 1,000 steps and reducing congestion from 100.0% to 99.88% in the benchmark runs) and outlines lightweight PyTorch inference (<5 ms target) for edge/ROS2 deployment on embedded modules such as NVIDIA Jetson.

---

## Repository Contents

* `Sankaralingam_2026_GAT_MAPPO_Warehouse_Congestion.pdf` — Standalone working paper / preprint (if included directly in the repo).
* **Interactive Simulation Notebook:** Run and inspect experiments directly in [Google Colab](https://colab.research.google.com/drive/1EezXH7MvOGzzmyI07bhxbUo9va4LewAj?usp=sharing).

---

## Quick Start (Google Colab)

1. Open the interactive notebook via the **Open In Colab** badge or link above.
2. Select a GPU runtime if available (`Runtime` -> `Change runtime type`).
3. Execute the environment wrapper, GAT-MAPPO training cells, and evaluation/plotting cells to reproduce the benchmark metrics.

---

## Citation

If you reference this working paper or code in your research, please cite:

```bibtex
@misc{sankaralingam2026gatmappo,
  author       = {Sankaralingam, Archana},
  title        = {Edge-AI Graph Attention Policy (GAT-MAPPO) for Dynamic Aisle Congestion \& Bottleneck Resolution in Automated High-Bay Warehouses},
  year         = {2026},
  howpublished = {Working Paper / Preprint (SSRN)},
  url          = {[https://colab.research.google.com/drive/1EezXH7MvOGzzmyI07bhxbUo9va4LewAj?usp=sharing](https://colab.research.google.com/drive/1EezXH7MvOGzzmyI07bhxbUo9va4LewAj?usp=sharing)}
}# GAT-MAPPO-Warehouse-Congestion
