# Contributing to AMM

## Workflow
1. Pull latest `main`: `git switch main && git pull --ff-only`.
2. Create a branch: `git switch -c feature/<area>-<short-task>` (or `docs/`, `fix/`).
3. Keep changes focused, run relevant checks, and do not commit credentials or generated build files.
4. Commit meaningful changes and push your branch.
5. Open a Pull Request (PR) to `main`, link the relevant Issue, and request one teammate review.
6. Merge only when checks pass and interfaces have been agreed by dependent teams.

## Ownership and reviews
The seven students are **proposed functional owners**, not enforced GitHub permissions. Assign GitHub usernames in `docs/team/OWNERS.md` once everyone joins. Cross-team changes must be reviewed by affected owners. Keep project-wide configuration and interface changes visible in PRs.

## Coding conventions
- Ubuntu 24.04; ROS 2 Jazzy; Gazebo Sim Harmonic where applicable.
- C++17 for ROS 2 control/navigation/manipulation integration; Python 3.12 for perception and ML utilities.
- Use ROS package names `amm_*`, descriptive snake_case topics, and frame names documented in `docs/interfaces/ROS_INTERFACES.md`.
- Never commit `ros2_ws/build`, `install`, `log`, virtual environments, datasets, model weights, credentials, or private keys.
- Do not commit directly to `main` after team collaboration begins; use PRs.

## Validation
```bash
source /opt/ros/jazzy/setup.bash
cd ros2_ws
colcon build --symlink-install
source install/setup.bash
colcon test
colcon test-result --verbose
```
Do not claim a package is functional merely because its empty scaffold builds.
