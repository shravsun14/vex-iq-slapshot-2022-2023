# VEX IQ Slapshot (2022–2023)

**Author:** Shravan Sundar  
**Role:** Assistant Programmer  
**Language:** VEXcode IQ Blocks & Python

## 📖 About
This repository contains the complete codebase for my team's robot during the **2022–2023 VEX IQ Competition Season: Slapshot**.

I served as an **Assistant Programmer** for the team. This code contributed to our robot's performance throughout the season, culminating in a **National Level Programming Award**.

The repository tracks the evolution of our code from early prototypes and local scrimmages (Highgate, MTS, QE) to the National Championships. It demonstrates a progression from block-based coding to Python integration for advanced control.

## 🤖 The Season: Slapshot
In the 2022–2023 game, **Slapshot**, the objective was to score points by removing discs from dispensers and shooting them under a bar into Goal Zones.

**Key Game Constraints & Strategies reflected in this code:**
* **Dispensers:** Algorithms to trigger Blue, Purple, and Yellow dispensers efficiently.
* **Shooting Mechanism:** Control loops for the flywheel (see `FlyCode2` and `NatsCode4`) to ensure consistent disc velocity.
* **Autonomous Period:** Pre-programmed routines (`BlueAuton`, `PurpleAuton`) to score points without driver input, utilising sensor feedback for navigation.
* **Endgame:** Positioning the robot to maximise contact with the fence zones.

## 📂 File Structure

### 🏆 World (International) Championships (Final Builds)
Although we qualified to the international World Championships through winning an award at the National Championships, I was unable to find any files which I coded.

### 🏆 National Championships (Final Builds)
The most advanced version of our code used at the National level.
* `NatsCode4(Proper Flywheel).iqblocks` - Final competition code with refined flywheel physics.
* `NatsCode4(Proper Flywheel).iqpython` - Python implementation of the Nationals code.
* `NatsDriver2.iqpython` & `NatsDriver3.iqpython` - Driver control iterations for the final robot.

### 📍 Local Competitions & Scrimmages
Code tailored for specific events and venues during the season.
* `QECompCode1.2.iqblocks` - Code used at the Queen Elizabeth's School competition.
* `MTS Code 1.1.iqblocks` - Code adapted for the Merchant Taylors' School event.
* `HighgateCode2.iqblocks` - Code used at the Highgate School scrimmage.

### ⚙️ Development & Prototypes
Early iterations and testing files.
* `AlphaCode1.1.iqblocks` - Initial codebase.
* `PrototypeCode3.4.iqblocks` & `PrototypeCode3.5.iqblocks` - Testing new mechanics.
* `Project.iqblocks` - Base project file.

### 🕹️ Autonomous & Skills
Files dedicated to autonomous routines and Virtual Skills challenges.
* `BlueAuton.iqblocks` - Autonomous routine starting from the Blue dispenser side.
* `PurpleAutonRight.iqblocks` & `PurpleYellowAuton.iqblocks` - Routines targeting Purple and Yellow dispensers.
* `VR Skills Code.iqblocksskills` - Code for the Virtual Skills simulation.

### 🔧 Sub-system Tests
* `FlyCode2.iqblocks` - Isolated testing for the flywheel launcher mechanism.

## 🚀 Usage
To view or edit these files:
1.  Install **VEXcode IQ** (version 2.0 or later).
2.  Open the `.iqblocks` files for Block-based projects.
3.  Open the `.iqpython` files to view the text-based Python implementation.

---
*Created by Shravan Sundar | 2022–2023 Season*
