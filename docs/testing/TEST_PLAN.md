# AMM test plan

## Stages
1. Static code/package checks: `colcon build`, `colcon test`, Python lint/unit tests.
2. Simulation: laser scan, odometry/TF validity, collision avoidance, blocked path behavior.
3. Bench hardware: encoder directions, watchdog, current draw, arm limits, emergency stop.
4. Perception calibration: camera intrinsics/extrinsics, ground-plane error, confidence threshold.
5. Integration: detection -> navigation -> pick -> delivery.

## Per-run record
Date, Git commit, environment version, hardware, scenario, expected behavior, observed behavior, metrics, logs/bag links (keep large bags out of Git), pass/fail, corrective action.

## Safety
No autonomous tests near people before e-stop, velocity limits, comms timeouts, and obstacle handling are verified.
