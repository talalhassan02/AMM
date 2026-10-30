# Vision and AI/ML supporting assets

Runtime ROS nodes belong in `ros2_ws/src/amm_perception` (split into additional ROS packages later if needed).

- `camera/`: calibration and camera placement experiments.
- `computer_vision/`: image processing and geometric localization notebooks/tools.
- `ai_ml/`: training/evaluation/inference support scripts.
- `datasets/`: dataset metadata only; raw images/labels in approved storage, not Git.

Computer Vision and AI/ML have separate workstream owners; both must agree on output schema, confidence, calibration and latency limits.
