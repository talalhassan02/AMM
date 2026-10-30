# Safety checklist — before hardware motion

- [ ] Physical emergency stop stops wheel and arm actuation.
- [ ] Watchdog disables motor output on stale control commands.
- [ ] Power rails, fusing, wire gauges, grounding and regulator capacity checked.
- [ ] Arm joint limits and gripper pinch zones identified.
- [ ] Robot starts with wheels lifted for first tests.
- [ ] LiDAR obstacle visibility and mechanical occlusion measured.
- [ ] Defined no-path fallback tested: wait, rotate, return-to-start; if blocked, stop and alert.
- [ ] Human supervisor present for first autonomous trials.
