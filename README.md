**Gripper_Robot**

A robotic gripper is essentially the "hand" of a robot. Just like your own hand allows you to interact with the world, the gripper is the end-effector that allows a robot to pick up, hold, and move objects. When designing your CAD model, thinking of it as a bridge between the rigid robotic arm and the irregular shapes of the real world is a great way to start.

<img width="579" height="549" alt="robot_Griper_image" src="https://github.com/user-attachments/assets/96fefa60-e39a-4921-94b1-173c1b4d037a" />

## How it Works

This gripper uses a **gear-driven linkage system**. When the center gear rotates, it turns the two side gears at the same time. This pushes the mechanical arms, allowing the gripper fingers to open and close evenly. 

## Overview

This repository contains the 3D CAD design of a **mechanically-synchronized robotic gripper**, intended for pick-and-place or end-effector applications. Instead of using two independent actuators (or a rack-and-pinion), this design uses:

- A **single input pinion** (small gear) meshed with **two output spur gears**, guaranteeing the jaws stay synchronized and open/close symmetrically from one drive.
- A **four-bar linkage** on each side connecting the driven gear to the jaw, converting gear rotation into the jaw's swinging/gripping motion.
- A **base plate** that houses all gear shafts and linkage pivots.

| Component | Description |
|---|---|
| Input pinion (small gray gear, bottom) | Driven by motor/servo; meshes with both output gears |
| Output spur gears (large gray gears) | Rotate in opposite directions from the pinion, driving each linkage |
| Four-bar linkage (light gray links) | Converts gear rotation into jaw motion; sets the jaw's motion path |
| Gripper jaws / fingers (tan) | Contact surfaces that close on the object |
| Base plate (cream/white) | Structural frame; holds all shaft bores and pivot points |
| Angle annotations (teal arcs) | Joint travel limits from a motion study (min/max link angles) |


## Repository Structure

```
robotic-gripper-cad/
├── README.md
├── LICENSE
├── CAD/
│   ├── native/              # Editable source files (.f3d, .stl, .ipt/.iam, .step-parametric, etc.)
│   ├── step/                # Neutral exchange format (.step / .stp)
│   └── drawings/            # 2D fabrication drawings (.pdf / .dxf for laser-cut parts, .dwg)
├── assets/
│   ├── renders/             # Isometric renders, exploded view
│   ├── motion_study/        # Screenshots/GIFs of open↔close motion, joint-angle plots
│   └── screenshots/         # Front/top/section views
├── docs/
│   ├── BOM.md                 # Bill of materials
│   ├── kinematics.md          # Linkage analysis, gear ratio derivation, angle-vs-opening plot
│   └── FEA/                   # Stress analysis on jaws/linkage (if performed)
└── .gitignore
```
---

## Bill of Materials (BOM)

| # | Part Name | Qty | Material | Notes |
|---|---|---|---|---|
| 1 | Base Plate | 1 | Acrylic / Plywood / 3D-print | Houses all shaft bores |
| 2 | Input Pinion Gear | 1 | Delrin / Nylon | Motor-driven |
| 3 | Output Spur Gear | 2 | Delrin / Nylon | Meshes with pinion |
| 4 | Linkage Arm — Upper | 2 | Acrylic / Aluminum | Connects gear to jaw |
| 5 | Linkage Arm — Lower | 2 | Acrylic / Aluminum | Secondary link in four-bar set |
| 6 | Gripper Jaw / Finger | 2 | Acrylic / Aluminum / 3D-print | Contact surface |
| 7 | Shaft / Pivot Pins | 6–8 | Steel dowel pin | Gear and linkage pivots |
| 8 | Retaining Rings / Washers | as needed | Steel | Axial shaft retention |
| 9 | Motor / Servo Mount | 1 | — | Interfaces pinion to actuator |

*(Update quantities/materials to match your actual model tree.)*


## 5. Tools & Software

- **CAD Software:** `Fusion 360` *(specify which you used — the joint-angle callouts look like a Fusion 360 "Motion Study" or Onshape "Assembly Mate" analysis)*

## Great for:
* DIY Robotics projects
* Student engineering demos
* 3D printing
