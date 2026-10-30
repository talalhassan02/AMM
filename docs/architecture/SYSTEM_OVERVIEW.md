# AMM system overview

## Intended data flow
Camera -> detection -> ground localization -> target pose -> mission manager -> Nav2 approach -> arm planning/control -> collection zone.

LD06 LiDAR + wheel odometry (+ optional IMU) -> SLAM/localization -> TF (`map`, `odom`, `base_link`) -> navigation.

## Planned compute
Raspberry Pi 5 runs onboard ROS 2 and arm/mission integration (subject to benchmarking); ESP32-S3 handles low-level wheel encoder and motor control. AI inference placement between Raspberry Pi / laptop / other compute is not finalized; test latency and networking before deciding.

## Design principles
- One ROS 2 workspace: `ros2_ws/src/amm_*` packages, no duplicate live source trees elsewhere.
- `simulation/`, `navigation/`, `manipulation/`, `perception/` at repository root hold **supporting non-package assets and docs**; runtime ROS packages stay under `ros2_ws/src/`.
- Define QoS, message types, frames, coordinate units and timeouts before connecting subsystems.
- Define emergency-stop and communication-loss behavior before powering actuators.
