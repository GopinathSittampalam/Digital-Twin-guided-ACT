# Data-Efficient Imitation Learning of Pick-and-Place: Digital Twin-Guided ACT

<!-- **Gopinath Sittampalam<sup>1</sup>, Daniel T. H. Lai<sup>1</sup>, K. Shanti Swarup<sup>2</sup>, Roopak Sinha<sup>1</sup>**

<sup>1</sup> School of Information Technology, Deakin University, Australia  
<sup>2</sup> Indian Institute of Technology Madras, India

> **Status:** submitted to *IEEE Robotics and Automation Letters* (under review).
> This page holds additional results, screen recordings and video demonstrations.
> The dataset and code will be released here after the paper is accepted. -->

[Paper (coming soon)](#) · [Videos](#videos) · [Additional results](#additional-results) · [Dataset and code](#dataset-and-code) · [Citation](#citation)

<table>
  <tr>
    <th align="center">Digital twin (screen recording)</th>
    <th align="center">Real Kinova Gen3 Lite arm</th>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="assets/videos/pick_place_adj_100demo_DT.mp4">
        <img src="assets/videos/dt_pick_place.gif" width="100%" alt="Digital twin view: the DT moves the arm above the cylinder, the pick policy grasps it, the DT carries it to the box, and the place policy releases it.">
      </a>
    </td>
    <td align="center" width="50%">
      <a href="assets/videos/Pick_place_adj_100demo.mp4">
        <img src="assets/videos/real_pick_place.gif" width="100%" alt="The real arm performing the same pick-and-place: approach, pick, transfer and place.">
      </a>
    </td>
  </tr>
</table>
<p align="center"><sub>Approach (DT) → pick (ACT) → transfer (DT) → place (ACT). Click a video to open the full-quality MP4.</sub></p>

---

## Overview

A robot can learn a manipulation skill by copying human demonstrations. But a single policy that learns a whole pick-and-place task must also learn **where the objects are** and **how to travel between them**, and that needs many demonstrations spread across the workspace.

We split the work between a **digital twin (DT)** and short learned policies:

- The **DT**, a live model of the robot and its workspace, tracks the objects with two depth cameras and carries out the parts of the task that need only an approximate position: moving the gripper above the object (*approach*) and carrying it to the box (*transfer*).
- Two short policies trained with **Action Chunking with Transformers (ACT)** carry out only the precise parts: grasping (*pick*) and releasing (*place*).
- The policies see only the **wrist camera** and output **relative Cartesian actions**: small movements of the gripper in *x*, *y*, *z* and yaw, measured from its current pose, instead of joint angles. Because the DT always delivers the gripper to about the same pose relative to the object, the skill to be learned is the same anywhere on the table.


<p align="center">
  <img src="assets/figures/system_overview.png" width="50%" alt="System overview: the DT positions the arm, records demonstrations and runs the trained ACT policies.">
</p>

The task is split into four stages. The DT runs the approach and transfer stages and hands over to the ACT policies for picking and placing:

<p align="center">
  <img src="assets/figures/four_stages.png" width="50%" alt="The four stages: approach (DT), pick (ACT), transfer (DT) and place (ACT).">
</p>

| Stage | Carried out by |
|---|---|
| 1. Approach: move the gripper above the cylinder | Digital twin |
| 2. Pick: line up, grasp and lift | ACT pick policy |
| 3. Transfer: carry the cylinder above the box | Digital twin |
| 4. Place: line up and release into the box | ACT place policy |

---

## Main results

We compare four approaches, one for each combination of **task form** (one policy for the whole task, or separate pick and place policies joined by the DT) and **action form** (joint angles or relative Cartesian movements). Each was trained on 25, 50, 75 and 100 demonstrations and tested **once at each of 87 marked positions** on a test mat that never appeared in the demonstrations.

**Whole-task success (out of 87 trials):**

| Approach | 25 demos | 50 demos | 75 demos | 100 demos |
|---|---|---|---|---|
| **DT + relative Cartesian subtask ACT (ours)** | **49 (56%)** | **52 (60%)** | **73 (84%)** | **81 (93%)** |
| DT + joint-angle subtask ACT | 0 (0%) | 1 (1%) | 0 (0%) | 3 (3%) |
| Full-task relative Cartesian ACT | 7 (8%) | 6 (7%) | 13 (15%) | 30 (34%) |
| Full-task joint-angle ACT (standard ACT) | 1 (1%) | 3 (3%) | 18 (21%) | 16 (18%) |

**Success rate against the number of demonstrations** for the pick stage, the place stage and the whole task. Error bars are 95% Wilson intervals:
 
<p align="center">
  <img src="assets/figures/fig_demo_comparison.png" width="70%" alt="Success rate of the pick stage, place stage and whole task for each approach with 25, 50, 75 and 100 demonstrations.">
</p>

Main findings:

- With only **25 demonstrations**, our approach completed the task more often than either full-task policy did with 100.
- **Splitting the task helps only together with relative Cartesian actions.** With joint angles, splitting the task made success worse, because the same small gripper correction needs different joint movements at different places on the table.
- Our pick success did **not depend on where the cylinder was** on the table. The full-task relative Cartesian policy's success did depend on position.

---
### Why each approach fails
 
The DT logs every step of every trial: the gripper position, the joint angles and the command sent to the arm. From these logs, each failed pick or place was given one cause:
 
<p align="center">
  <img src="assets/figures/fig_failure_causes.png" width="70%" alt="Causes of the failed pick and place stages for each approach and number of demonstrations.">
</p>
 
- **Our approach** mostly failed by **near misses**: 62 of its 65 failed picks closed the gripper within 5 cm of the cylinder's centre.
- **The joint-angle subtask policies** mostly **lost the target**: the arm swung away from the object, often because of a wrong prediction for the base joint.
- **The full-task joint-angle policy** most often closed the gripper far from the cylinder, or never reached it.
- **The full-task relative Cartesian policy** often drifted away, and it was the only approach that asked the arm to reach targets outside its reach.


## Additional results
 
### Workspace maps for every approach and number of demonstrations
 
The paper shows the workspace maps only for our approach with 100 demonstrations. Here are the maps for **all four approaches with 25, 50, 75 and 100 demonstrations**, seen from above with the robot base at the bottom (the black square) and the robot's left on the left:
 
- **Top row (pick):** where the cylinder was in each trial.
- **Bottom row (place):** where the box was in each trial.
- **Green circles** are successes, **red crosses** failures, and **blue dots** the positions where demonstrations were recorded. All four approaches were trained on the same demonstrations, so the blue dots are the same in every map.
- Each of the 87 test positions is shown once, keeping the most successful attempt there, so the counts match the paper.
- For the two full-task approaches, the place row shows only the trials in which the cylinder was picked.
 
#### DT + relative Cartesian subtask ACT (ours)
 
<p align="center">
  <img src="assets/figures/workspace_map/workspace_maps_ours.png" width="100%" alt="Workspace maps for our approach with 25, 50, 75 and 100 demonstrations">
</p>
 
Successes are spread across the whole workspace, including positions between the demonstrations, at every number of demonstrations.
 
#### DT + joint-angle subtask ACT
 
<p align="center">
  <img src="assets/figures/workspace_map/workspace_maps_dt_joint_subtasks.png" width="100%" alt="Workspace maps for the joint-angle subtask approach with 25, 50, 75 and 100 demonstrations">
</p>
 
With the same DT and the same demonstrations, but joint-angle actions, the pick and place policies fail almost everywhere.
 
#### Full-task joint-angle ACT (standard ACT)
 
<p align="center">
  <img src="assets/figures/workspace_map/workspace_maps_full_task_joint.png" width="100%" alt="Workspace maps for the full-task joint-angle policy with 25, 50, 75 and 100 demonstrations">
</p>
 
#### Full-task relative Cartesian ACT
 
<p align="center">
  <img src="assets/figures/workspace_map/workspace_maps_full_task_relative_cartesian.png" width="100%" alt="Workspace maps for the full-task relative Cartesian policy with 25, 50, 75 and 100 demonstrations">
</p>
 
The full-task relative Cartesian policy picks more often on the robot's right than on its left.
 
### Carry paths: demonstrations against full-task policies
 
In the full-task demonstrations, the DT carried the cylinder from the grasp spot to the box. Its carry was almost a straight line. The full-task policies had to learn this carry from those demonstrations, and they did not copy it well:
 
<p align="center">
  <img src="assets/figures/carry_path_comparison-v1.png" width="100%" alt="Carry paths of the demonstrations and of the two full-task policies, and how much longer than a straight line each was">
</p>
 
- **Left three panels:** each line is one carry, stretched so that it runs from its start (0) to its end (1), with its sideways distance from the straight line between them. A perfectly straight carry is the dashed line.
- **Right panel:** how much longer each carry was than the straight line (1.00 = perfectly straight).
 
| | Carries measured | Median path ÷ straight line | Median sideways stray |
|---|---|---|---|
| Demonstrations (DT) | 90 | 1.00 | 0.6 cm |
| Full-task relative Cartesian ACT | 33 | 1.19 | 5.5 cm |
| Full-task joint-angle ACT | 28 | 1.25 | 3.9 cm |
 
Only the transfer itself is measured: from 3 cm after leaving the grasp spot to 3 cm before the release spot, so the small adjustments of picking and placing are left out. Policy carries are from successful full-task trials, with all demonstration counts together. Carries are counted only where the grasp and release could be found in the log: 90 of the 100 demonstrations, and 33 of 56 and 28 of 38 successful trials of the two full-task policies. In our approach this carry is done by the DT and is never learned.
 
---

## Videos

<!-- Add one entry per video. GitHub plays .mp4 files linked from the repository, or use YouTube links. -->

| Video | Description |
|---|---|
| [Full trial: our approach](https://gopinathsittampalam.github.io/Digital-Twin-guided-ACT/assets/videos/Pick_place_adj_100demo.mp4) | DT approach → pick policy → DT transfer → place policy |
| [Demonstration recording](#) | Teleoperation through the DT, with the random hover offset before each learned stage |
| [Comparison of the four approaches](#) | The same cylinder position for each approach |
| [Typical failures](#) | Missed grasp (ours), drifting (full-task relative Cartesian), sudden base-joint swing (joint-angle subtasks) |
| [DT screen recording](https://gopinathsittampalam.github.io/Digital-Twin-guided-ACT/assets/videos/pick_place_adj_100demo_DT.mp4) | Live DT view in the browser: tracked objects, planned path and hand-over |

---

## Hardware and software

| Component | Used in this work |
|---|---|
| Robot arm | Kinova Gen3 Lite with two-finger gripper [Kortex API](https://github.com/Kinovarobotics/Kinova-kortex2_Gen3_G3L) |
| Cameras | Wrist camera; two Intel RealSense D435 depth cameras beside the table |
| Digital twin | URDF model, browser view with [Viser](https://github.com/nerfstudio-project/viser), inverse kinematics with [Pink](https://github.com/stephane-caron/pink) |
| Learning | ACT from [LeRobot](https://github.com/huggingface/lerobot) |
| Training | NVIDIA GeForce RTX 4080 (16 GB) |

---

## Dataset and code

**Coming after acceptance.** We plan to release:

- [ ] Demonstration datasets in LeRobot format (100 whole-task demonstrations, with the pick and place subsets) in both action forms
- [ ] DT code: object tracking, camera calibration, approach and transfer planning, hand-over and safety checks
- [ ] Scripts that convert joint-angle datasets into relative Cartesian actions
- [ ] Training configurations and trained policies
- [ ] Trial and step logs, with the analysis scripts used for the figures

Watch or star this repository to be notified when they are released.

---

## Citation

If you find this work useful, please cite:

<!-- ```bibtex
@article{sittampalam2026dtact,
  title   = {Data-Efficient Imitation Learning of Pick-and-Place: Digital Twin-Guided {ACT}},
  author  = {Sittampalam, Gopinath and Lai, Daniel T. H. and Swarup, K. Shanti and Sinha, Roopak},
  journal = {IEEE Robotics and Automation Letters},
  year    = {2026},
  note    = {Under review}
}
``` -->

---

## Contact

<!-- Gopinath Sittampalam, School of Information Technology, Deakin University. Email: s226069792@deakin.edu.au -->
