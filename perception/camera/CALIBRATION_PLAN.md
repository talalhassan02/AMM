# Single RGB camera calibration plan

1. Record camera model/resolution, focus settings, fixed mount position and joint/robot frames.
2. Collect checkerboard/ChArUco views for intrinsic calibration; validate reprojection error.
3. Measure camera-to-base extrinsic transform and ground plane in fixed test configuration.
4. Use ray-plane intersection or known marker geometry for floor target range; monocular YOLO bounding boxes alone do not provide metric depth.
5. Evaluate localization against measured ground truth at multiple ranges and orientations.
6. Recalibrate whenever camera pole, tilt, focus or resolution changes.

Do not promise 2 cm localization accuracy without measured validation.
