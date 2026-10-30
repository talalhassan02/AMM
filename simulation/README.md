# Simulation assets

Use ROS package `ros2_ws/src/amm_simulation` as the runtime integration entry point. This top-level directory holds source worlds, models, scenarios and supporting notes until packaged.

- `worlds/`: Gazebo Sim SDF world source files.
- `models/`: custom meshes/material assets (review license before sharing).
- `scenarios/`: test cases such as blocked corridor, static obstacles, return-to-start.

Previously developed Part1 Gazebo worlds should be imported only after checking sensor naming, bridges and launch files. Avoid duplicate LiDAR sensor names.
