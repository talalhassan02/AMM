# ESP32-S3 motor controller

## Planned requirements
- Read four motor encoders; command two left/right control channels if using skid steering.
- Report wheel speed/position and receive safe setpoints from ROS host.
- Closed-loop speed control and a watchdog; stop on loss of connection.

## To decide
Transport (micro-ROS or custom serial), sampling rate, motor driver interface, pin map, firmware framework, and protection tests.

**Status:** implementation not started. Keep any experimental code separate from production firmware.
