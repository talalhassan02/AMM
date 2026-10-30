# ROS interfaces registry — proposals, not implemented

These names and messages are **drafts**; finalize with the team before writing cross-package code.

| Producer | Consumer | Draft interface | Type / frame | Status |
|---|---|---|---|---|
| LD06 driver | SLAM/Nav2 | `/scan` | `sensor_msgs/msg/LaserScan`, lidar frame | Proposed |
| Odometry node | Nav2/TF | `/odom` | `nav_msgs/msg/Odometry`, `odom` -> `base_link` | Proposed |
| Camera driver | Perception | `/camera/image_raw` | `sensor_msgs/msg/Image` | Proposed |
| Camera calibration | Perception | `/camera/camera_info` | `sensor_msgs/msg/CameraInfo` | Proposed |
| Perception | Mission | `/amm/targets` | custom contract TBD | TBD |
| Mission | Nav2 | navigation action | `nav2_msgs/action/NavigateToPose` | Proposed |
| Mission | Manipulation | pick/place action | custom contract TBD | TBD |
| Safety monitor | Wheel controller | stop command | contract TBD | TBD |

## Frame conventions — proposed
`map` -> `odom` -> `base_link` -> `lidar_link`, `camera_link`, `arm_base_link` (actual robot description and URDF determine fixed transforms). For target positions, explicitly state the frame and timestamp. Units: metres, radians, seconds (SI).

## Interface change checklist
Owner, message/action type, topic or action name, frame, rate, QoS, timestamp, timeout, failure behavior, validation test.
