# AMM coding-agent instructions

## Project
Autonomous Mobile Manipulator for warehouse monitoring and recovery. The minimum mission is detect a lightweight fallen object, navigate to it, pick it, and place it in a collection area.

## Constraints
- Primary workstation: Ubuntu 24.04 + ROS 2 Jazzy; Gazebo Sim Harmonic.
- Onboard: Raspberry Pi 5, ESP32-S3, Raspberry Pi Camera Module 3 (single RGB), LD06 2D LiDAR, hobby-servo 6-DOF arm.
- Navigation/control/manipulation integration in C++ where appropriate; computer vision and AI/ML in Python.
- Treat hardware dimensions, power, topics, frames, and mounting geometry as **unverified unless documented**. Do not invent measurements.
- Do not rewrite existing ROS 2 packages or simulation artifacts without reviewing current code and discussing compatibility.
- Do not execute hardware motion, flash firmware, push commits, install packages, or change system config without explicit approval.
- Never commit datasets, weights, tokens, secrets, build/install/log folders, or test recordings containing private information.

## Working rules
1. Inspect relevant `package.xml`, `CMakeLists.txt`, launch files, configuration, and docs before edits.
2. Keep each PR small, with tests and a clear rationale.
3. Use `docs/interfaces/ROS_INTERFACES.md` as the proposed interface registry; update it before cross-package API changes.
4. Distinguish placeholders/design proposals from implemented features.
5. Use `colcon build --symlink-install` and relevant tests to verify changes.
