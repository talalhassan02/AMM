# Embedded firmware

- `esp32_motor_controller/`: ESP32-S3 firmware code and testing documentation.
- `servo_interface/`: optional servo interfacing experiments; do not duplicate canonical arm ROS package.

Before enabling motor outputs define command timeout, emergency stop, encoder direction, wheel calibration and safe default state. Firmware build system (ESP-IDF/PlatformIO/micro-ROS) remains to be selected.
