# AMM — team workspace guide

**Repository:** https://github.com/talalhassan02/AMM

This file explains the folder roles without replacing the existing top-level README.

## Workspace layout
`ros2_ws/src/amm_*` contains the executable ROS 2 source packages. All other top-level workstream folders contain design files, supporting configuration, documentation, datasets metadata and non-package utilities. Do not duplicate a package in `navigation/` or `perception/`.

## Current status
Nine ROS 2 packages scaffolded and built in Jazzy; building package skeletons is not proof of robot functionality. Confirm measured hardware decisions and interfaces in docs before implementing actuation.

## First setup
```bash
git clone https://github.com/talalhassan02/AMM.git
cd AMM
source /opt/ros/jazzy/setup.bash
cd ros2_ws
colcon build --symlink-install
source install/setup.bash
ros2 pkg list | grep '^amm_'
```

## Team participation
Read `docs/team/ONBOARDING.md`, `CONTRIBUTING.md` and `docs/interfaces/ROS_INTERFACES.md`. Use feature branches and PRs. Each workstream owner maintains its folder README and an Issue list with acceptance criteria. Never upload private credentials or large training data.

## Directory ownership
| Directory | Purpose |
|---|---|
| `mechanical/` | CAD, mounting and fabrication |
| `electronics/` | power, schematics, wiring |
| `hardware/` | BOM and component documentation |
| `firmware/` | ESP32 motor firmware and optional servo interface |
| `ros2_ws/src/` | canonical ROS 2 packages |
| `simulation/` | Gazebo worlds and scenario inputs |
| `navigation/` | map/config/supporting files |
| `manipulation/` | calibration/config/supporting files |
| `perception/` | camera/CV/ML supporting assets |
| `docs/` | specs, decisions, interfaces, testing and team |
| `scripts/`, `tests/`, `assets/` | cross-project support |
