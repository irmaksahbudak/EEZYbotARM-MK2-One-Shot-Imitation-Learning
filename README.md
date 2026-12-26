# EEZYbotARM MK2 | One-Shot Imitation Learning

**From a single robot demonstration to a new cube-to-ring trajectory**

## Project Overview

Can a robot learn how to pick up a cube and place it inside a ring from one video, then adapt the motion when the target moves?

This thesis project combines computer vision, Dynamic Movement Primitives (DMPs) and inverse kinematics on an EEZYbotARM MK2. A single **robot demonstration** supplies the motion for the approach and transfer models. The planner uses those models to generate paths for new target positions without retraining.

The project evaluates two complementary outcomes. In software, the learned paths adapt to different cube and ring positions. In a physical trial, the robot autonomously grasped the cube, lifted it, carried it to the ring and released it. The cube stayed inside the ring after the gripper withdrew.

## System Architecture

The visual pipeline identifies objects, motion and interactions. The planner learns from reconstructed gripper motion. A separate video review checks whether the physical trial reproduced the task sequence.

```mermaid
flowchart TD
    A["Single robot demonstration"] --> B["SAM 2.1: cube segmentation"]
    A --> C["CoTracker3: point tracking"]
    A --> D["ArUco: marker observations"]
    B --> E["Interaction analysis and FSM"]
    C --> E
    D --> E
    E --> F["Object-oriented task graph and phase intervals"]
    D --> G["Joint PnP for the cube and 3D pose for the gripper"]
    F --> H["Learn approach and transfer DMPs"]
    G --> H
    I["New start, cube and ring positions"] --> J["DMP rollout"]
    H --> J
    J --> K["Candidate tool path and offline IK checks"]
    L["Physical pick-and-place trial"] --> M["Video review of grasp, transport and release"]
    F --> M
```

## Robotic Arm and Hardware

| Component | Role |
| --- | --- |
| EEZYbotARM MK2 | Servo-driven base, shoulder and forearm with a two-jaw gripper |
| ESP32-S3 | Embedded servo control and kinematic calculations |
| Everest RGB camera | 1920 × 1080 video for the registered demonstration |
| Flask interface | Target detection, trajectory preview and IK inspection |
| Marked cube and ring | Grasp object and placement target |

The setup uses ArUco markers to identify the two cube faces (ID05 and ID06), the ring (ID09), the gripper (ID29), the table reference (ID13) and the robot base reference (ID33).

## Visual Understanding (SAM2, CoTracker3, ArUco)

**SAM 2.1 Tiny** propagates the cube mask across frames. **CoTracker3** follows selected points on the cube and gripper and reports their visibility. **ArUco** supplies independently detected marker corners for checking the image tracks and estimating pose.

In the physical trial’s sampled approach, lift and transport windows, the mask contained the centre of ID06 in all 111 evaluable frames. This measures point containment. During release, the mask extended onto the ring rim and CoTracker3 reported the cube point as visible in only 12 of 28 samples. These observations show why the release decision also needs evidence from the surrounding frames.

## 3D Pose Estimation (Joint PnP)

The cube carries two markers on perpendicular faces. Joint Perspective-n-Point (PnP) uses their eight corners in a common object frame to estimate one rigid pose. The pipeline checks visibility, positive depth, reprojection error and temporal consistency before accepting an estimate.

The Everest recording used for learning passed all 74 background registration checks. It provided 3,025 accepted ID29 poses across 3,308 frames. The gripper trajectory is expressed relative to ID33 in millimetres. ID29 tracks the marker centre. Converting it to the tool centre point (TCP) requires the marker orientation and a validated rigid offset.

## Task Understanding (FSM and Object-Oriented Graph)

A finite state machine (FSM) uses changes in object motion, gripper motion and their relative position to identify candidate interactions. An object-oriented graph records the entities, phase transitions and observed relationships. Visual review resolves events such as release when the cube markers disappear.

The task description distinguishes nine stages:

**Initial scene → Approach → Grasp candidate → Lift → Transport → Target approach → Release candidate → Release confirmed → Task end**

The lift provides evidence of a grasp when the cube rises with the jaws. Separation becomes visible when the gripper withdraws and the cube stays in the ring.

## One-Shot Imitation Learning (Dynamic Movement Primitives)

One recorded robot motion supplies two Cartesian DMPs. The approach model learns the path towards the cube. The transfer model learns the motion from pickup towards the ring. Each model stores a phase-dependent forcing term that shapes the trajectory.

| Phase | Basis functions | Direct ID29 observations | Reconstruction RMSE | Held-out RMSE |
| --- | ---: | ---: | ---: | ---: |
| Approach | 32 | 724 of 880 | 2.01 mm | 2.45 mm |
| Transfer | 48 | 1,189 of 1,245 | 3.22 mm | 3.88 mm |

The evaluation held out interleaved ten-frame blocks from the same demonstration across five folds, with shared phase boundaries. The errors describe the fit to observed marker positions. The model generates a continuous path across the 212 samples with missing observations. The largest transfer residual was 27.45 mm, illustrating the limits of an average error alone.

## Trajectory Generalization and Inverse Kinematics

The planner updates the start and goal of each phase and integrates the DMP dynamics with the learned weights. Two retargeting experiments illustrate this adaptation. The planned ID29 transfer endpoints were near −130 mm and +100 mm along the ID33 Y axis. Both paths retained the demonstrated approach and lift sequence.

The offline V4.3 IK model checks candidate TCP targets against the joint limits and a 5 mm position tolerance. Local replanning resolved 44 rejected approach targets. After replanning and retiming, all 2,125 candidate targets passed the numerical IK check, with simulated joint speeds limited to 30°/s.

These checks used estimated orientations where observations were missing. The TCP offset and physical clearance require independent validation before executing the full learned path.

## Real-World Autonomous Pick-and-Place

The physical trial followed the demonstrated task sequence. The gripper closed around the cube, lifted it off the support, transported it towards the ring and released it above the opening. The cube settled inside the ring and remained there through the last frame.

| Observation | Evidence from the final recording |
| --- | --- |
| Grasp and transport | Median cosine similarity of 0.999 between cube and gripper displacement directions over 108 moving half-second intervals |
| Placement | 64.33 s from approach onset to visible settlement on the video timeline |
| Retention | The cube remained visible inside the ring after the gripper retracted |

The recording documents one completed trial. Camera registration for this clip and a synchronised controller log were unavailable for metric validation. The exact executed rollout, physical tracking error and placement error in millimetres remain unmeasured.

## Project Team and Acknowledgments

- **Project team** · Irmak Şahbudak and Tuna
- **Thesis advisor** · Ali Can Erüst

We thank **Muğla Milli Teknoloji Atölyesi** and **Ayşe Hoca** for their technical support throughout the project.

## Source Code Availability

The source code will be made publicly available following the completion of the thesis process.
