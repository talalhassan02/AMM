# Mission scope (baseline)

## Minimum demonstrable mission
1. Autonomously detect a lightweight product on the floor using one RGB camera.
2. Estimate ground-relative target position using calibrated geometry and the robot TF tree.
3. Navigate safely around static obstacles to an approach pose.
4. Pick an object of approximately 100 g or less with the 6-DOF hobby-servo arm.
5. Drop it at a designated collection area and report mission result.

## Optional extensions
Misplaced-item monitoring, missing or damaged item detection, more complex mission planning. Keep out of minimum acceptance criteria until proven feasible.

## Key engineering constraints
Robot works in small warehouse demonstration; current simulation goal ~20 × 20 m. Differential/skid-steer 4-wheel drive planned. Two chassis plates with LD06 LiDAR between plates; verify 360° clearance experimentally. One standard Pi Camera Module 3. Battery/voltage rails and final chassis footprint still require validation.

## Proposed validation targets (not measured results)
- Picking success ≥ 80% over 20 trials.
- Navigation goal error ≤ 5 cm in defined test conditions.
- Visual localization error ≤ 2 cm in calibrated test conditions.
- Vision inference latency ≤ 100 ms on chosen deployment hardware (subject to measurement).
- Mission success ≥ 3/5 complete trials.

Document ground truth, equipment, test conditions and actual achieved values in `docs/testing/`.
