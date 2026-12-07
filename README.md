# AMM — Autonomous Mobile Manipulator for Warehouse Monitoring and Recovery

A ROS 2 mobile manipulator that patrols a warehouse, detects anomalies, and recovers from them by picking up and relocating objects. Graduation project, built by a seven-student team.

> **Status: design baseline.** This repository currently holds the design documentation and the package scaffolds. Firmware and ROS 2 implementation have not started, and nothing here has been validated on hardware. See [docs/testing/TEST_PLAN.md](docs/testing/TEST_PLAN.md) for what is planned and what has actually been run.

## What the robot does

1. Drives a warehouse route and maps it (SLAM + Nav2).
2. Detects a target object with the camera (YOLO) and localises it in the `map` frame.
3. Navigates to it, picks it up with the arm (MoveIt 2), and delivers it to the drop-off point.
4. Stops and reports if a step fails instead of continuing blind.

## Hardware

| Part | Role |
|---|---|
| Raspberry Pi 5 | Onboard ROS 2 computer |
| ESP32-S3 | Motor control, encoder feedback, watchdog |
| Four DC geared motors | Differential drivetrain |
| LD06 LiDAR | SLAM and obstacle avoidance |
| Camera | Object detection and metric localisation |
| Servo arm | Pick and place |

## Software stack

- Ubuntu 24.04, ROS 2 Jazzy, Gazebo Sim Harmonic
- C++17 for control, navigation and manipulation; Python 3.12 for perception
- Packages are named `amm_*` (for example `amm_bringup`)

## Repository layout

```
docs/            design baseline: requirements, architecture, interfaces, safety,
                 test plan, decisions, ownership
ros2_ws/src/     ROS 2 packages (amm_*)
firmware/        ESP32-S3 motor control and servo interface firmware
electronics/     power budget, wiring and schematics
hardware/        BOM and component notes
mechanical/      chassis, mounts and assembly
navigation/      Nav2 configuration and maps
perception/      camera calibration, datasets, model training and inference
manipulation/    arm calibration and MoveIt configuration
simulation/      Gazebo worlds, models and scenarios
tests/           cross-package test notes
scripts/         helper scripts
```

## Build and test

```bash
source /opt/ros/jazzy/setup.bash
cd ros2_ws
colcon build --symlink-install
source install/setup.bash
colcon test
colcon test-result --verbose
```

A package that builds is not a package that works. Test results go in the format [docs/testing/TEST_PLAN.md](docs/testing/TEST_PLAN.md) defines.

## Documentation

- [docs/README.md](docs/README.md) — index of the design documentation
- [docs/interfaces/ROS_INTERFACES.md](docs/interfaces/ROS_INTERFACES.md) — topics, frames and contracts (draft)
- [docs/testing/TEST_PLAN.md](docs/testing/TEST_PLAN.md) — test stages and per-run record
- [CONTRIBUTING.md](CONTRIBUTING.md) — branch, PR and review workflow

## Team and ownership

Seven workstreams: mechanical, electronics and power, embedded wheel control, SLAM/Nav2 and simulation, arm and manipulation, computer vision, AI/ML. Owner handles live in [docs/team/OWNERS.md](docs/team/OWNERS.md).

## Contributing

Work on a branch, open a pull request against `main`, link the issue it closes, and get one review from an affected workstream. Do not commit build output, datasets, model weights or credentials.

## License

Not chosen yet. Add a license file before making this repository public.
