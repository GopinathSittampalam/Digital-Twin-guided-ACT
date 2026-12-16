# Data-Efficient Imitation Learning of Pick-and-Place: Digital Twin-Guided ACT

**Gopinath Sittampalam<sup>1</sup>, Daniel T. H. Lai<sup>1</sup>, K. Shanti Swarup<sup>2</sup>, Roopak Sinha<sup>1</sup>**

<sup>1</sup> School of Information Technology, Deakin University, Australia  
<sup>2</sup> Indian Institute of Technology Madras, India

> **Status:** submitted to *IEEE Robotics and Automation Letters* (under review).
> This page holds additional results, screen recordings and video demonstrations.
> The dataset and code will be released here after the paper is accepted.

[Paper (coming soon)](#) · [Videos](#videos) · [Additional results](#additional-results) · [Dataset and code](#dataset-and-code) · [Citation](#citation)

<!-- Replace with the teaser video or GIF -->
<p align="center">
  <img src="assets/teaser.gif" width="80%" alt="The DT moves the arm above the cylinder, the pick policy grasps it, the DT carries it to the box, and the place policy releases it.">
</p>

---

## Overview

A robot can learn a manipulation skill by copying human demonstrations. But a single policy that learns a whole pick-and-place task must also learn **where the objects are** and **how to travel between them**, and that needs many demonstrations spread across the workspace.

We split the work between a **digital twin (DT)** and short learned policies:

- The **DT**, a live model of the robot and its workspace, tracks the objects with two depth cameras and carries out the parts of the task that need only an approximate position: moving the gripper above the object (*approach*) and carrying it to the box (*transfer*).
- Two short policies trained with **Action Chunking with Transformers (ACT)** carry out only the precise parts: grasping (*pick*) and releasing (*place*).
- The policies see only the **wrist camera** and output **relative Cartesian actions**: small movements of the gripper in *x*, *y*, *z* and yaw, measured from its current pose, instead of joint angles. Because the DT always delivers the gripper to about the same pose relative to the object, the skill to be learned is the same anywhere on the table.


<p align="center">
  <img src="assets/figures/system_overview.png" width="70%" alt="System overview: the DT positions the arm, records demonstrations and runs the trained ACT policies.">
</p>

The task is split into four stages. The DT runs the approach and transfer stages and hands over to the ACT policies for picking and placing:

<p align="center">
  <img src="assets/figures/four_stages.png" width="60%" alt="The four stages: approach (DT), pick (ACT), transfer (DT) and place (ACT).">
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

See the paper for the statistical tests (Wilson intervals, Fisher's exact test, logistic regression) and the full failure analysis.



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
 
See the paper for the statistical tests (Wilson intervals, Fisher's exact test, logistic regression) and the full failure analysis.
---

## Videos

<!-- Add one entry per video. GitHub plays .mp4 files linked from the repository, or use YouTube links. -->

| Video | Description |
|---|---|
| [Full trial: our approach](#) | DT approach → pick policy → DT transfer → place policy |
| [Demonstration recording](#) | Teleoperation through the DT, with the random hover offset before each learned stage |
| [Comparison of the four approaches](#) | The same cylinder position for each approach |
| [Typical failures](#) | Missed grasp (ours), drifting (full-task relative Cartesian), sudden base-joint swing (joint-angle subtasks) |
| [DT screen recording](#) | Live DT view in the browser: tracked objects, planned path and hand-over |

---

## Additional results

<!-- Add the figures and tables that did not fit in the paper -->

- Workspace maps (where each trial succeeded or failed) for **every approach and number of demonstrations**, not only the 100-demonstration maps shown in the paper.
- Pick and place success for each approach, with 95% Wilson intervals.
- Failure causes for each approach and stage, from the DT's step logs.
- Carry-path comparison: the DT's straight transfer in the demonstrations against the paths learned by the full-task policies.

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

```bibtex
@article{sittampalam2026dtact,
  title   = {Data-Efficient Imitation Learning of Pick-and-Place: Digital Twin-Guided {ACT}},
  author  = {Sittampalam, Gopinath and Lai, Daniel T. H. and Swarup, K. Shanti and Sinha, Roopak},
  journal = {IEEE Robotics and Automation Letters},
  year    = {2026},
  note    = {Under review}
}
```

---

## Contact

Gopinath Sittampalam, School of Information Technology, Deakin University. Email: s226069792@deakin.edu.au

## Acknowledgements

<!-- Funding, lab and colleagues -->
