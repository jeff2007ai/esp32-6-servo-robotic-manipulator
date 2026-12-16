<img width="900" height="1600" alt="WhatsApp Image 2026-12-16 at 9 57 54 AM" src="https://github.com/user-attachments/assets/94ca07d7-3185-4611-bd83-a41a83946cc9" />
<img width="900" height="1600" alt="WhatsApp Image 2026-12-15 at 8 16 17 PM" src="https://github.com/user-attachments/assets/c11e2241-a291-40eb-a6cc-6145fddaf7d7" />

# ESP32 6 DOF-Servo Robotic Manipulator

**V1 – Functional Prototype**

An ESP32-based robotic manipulator featuring six servo actuators, Wi-Fi-based wireless control, a custom WebSocket-powered web dashboard, incremental motion control, and a dual-buck-converter power distribution architecture.


---

## 1. Project Overview

This project focuses on the design, development, and integration of a custom 6-servo robotic manipulator controlled by an ESP32 microcontroller.

The system provides wireless manual control through a custom web-based dashboard, allowing individual joint positioning and continuous bidirectional base rotation.

The V1 implementation integrates embedded firmware, PWM-based actuator control, WebSocket communication, servo calibration, mechanical integration, and distributed power management.

The primary objective of V1 is to establish a functional electromechanical control architecture that serves as the foundation for future kinematic modelling and automated robotic manipulation.

## 2. Hardware Specifications

### Main Controller

| Component              | Specification        |
| ---------------------- | -------------------- |
| Microcontroller        | ESP32 DevKit V1      |
| Wireless Communication | Wi-Fi                |
| Communication Protocol | WebSocket            |
| Servo Control          | PWM                  |
| Servo Library          | ESP32Servo           |
| Power Source           | 3S Li-ion Battery    |
| Voltage Regulation     | Dual Buck Converters |

### Servo Configuration

| Actuator     | Servo Model | Nominal Range            | Function             |
| ------------ | ----------- | ------------------------ | -------------------- |
| Base         | MG995       | 360° continuous rotation | Base rotation        |
| Joint 1      | MG995       | 180°                     | Shoulder positioning |
| Joint 2      | MG995       | 180°                     | Elbow positioning    |
| Joint 3      | MG90S       | 180°                     | Intermediate joint   |
| Joint 4      | MG90S       | 180°                     | Wrist positioning    |
| End Effector | MG90        | 180°                     | Gripper actuation    |

The base uses a continuous-rotation servo, while the remaining five servos provide positional actuation.

## 3. GPIO Configuration

The following GPIO mapping is implemented in the V1 firmware.

| Actuator | ESP32 GPIO |
| -------- | ---------: |
| Base     |    GPIO 27 |
| Joint 1  |    GPIO 26 |
| Joint 2  |    GPIO 25 |
| Joint 3  |    GPIO 23 |
| Joint 4  |    GPIO 18 |
| Gripper  |    GPIO 19 |

## 4. Software Architecture

The embedded control system is implemented using the Arduino framework for ESP32.

### Libraries

- `WiFi.h` – Wireless network connectivity.
- `WebServer.h` – HTTP web server.
- `WebSocketsServer.h` – WebSocket communication.
- `ESP32Servo.h` – Servo PWM generation and actuator control.

### Communication Architecture

The ESP32 operates in Wi-Fi Station (STA) mode and hosts two communication services:

| Service          | Port | Purpose                     |
| ---------------- | ---: | --------------------------- |
| HTTP Web Server  |   80 | Serves the web dashboard    |
| WebSocket Server |   81 | Real-time actuator commands |

The dashboard is embedded directly into the ESP32 firmware using a program-memory string and served to connected clients.

### Web Dashboard

The custom control interface uses:

- HTML – Dashboard structure.
- CSS – User interface styling.
- JavaScript – Interactive control logic.
- WebSocket API – Bidirectional communication.

### Control Features

- Individual joint positioning through sliders.
- Continuous base rotation using hold-to-move buttons.
- Keyboard-based base control using left and right arrow keys.
- Touch and pointer interaction for wireless control.
- Automatic WebSocket reconnection.
- Base stop command when the browser loses focus.
- Base rotation timeout protection.

## 5. Servo Calibration and Motion Control

Each positional servo operates within a software-defined angular range to restrict movement to calibrated mechanical limits.

### Calibrated Operating Ranges

| Actuator | Minimum Angle | Maximum Angle |
| -------- | ------------: | ------------: |
| Joint 1  |          150° |          180° |
| Joint 2  |          100° |          180° |
| Joint 3  |            0° |           90° |
| Joint 4  |           20° |          140° |
| Gripper  |           40° |          110° |

These are software operating limits, not the full mechanical ranges of the servos.

### Incremental Motion Control

The firmware implements independent incremental position updates for all five positional actuators.

| Parameter           |                    Value |
| ------------------- | -----------------------: |
| PWM Frequency       |                    50 Hz |
| Movement Step       |                       1° |
| Step Interval       |                    20 ms |
| Servo Update Method |  Incremental positioning |
| Target Control      | Independent per actuator |

The controller progressively updates the commanded angle towards the target position instead of immediately applying the final target angle.

This provides smoother commanded movement and reduces abrupt position changes.

### Lazy Servo Attachment

The five positional servos remain detached during system startup.

A servo is attached to its corresponding GPIO only when its control slider is first activated.

This implementation avoids commanding all positional servos to move during startup.

**Position estimation limitation:** The firmware assumes that a newly activated positional servo is initially at its configured minimum angle. Actual physical position is not measured because the system does not currently use position-feedback sensors.

## 6. Base Rotation Control

The base uses an MG995 continuous-rotation servo.

Unlike positional servos, its control signal determines rotational direction and speed rather than a target angular position.

### Pulse-Width Configuration

| Command | Pulse Width | Function       |
| ------- | ----------: | -------------- |
| Left    |     1560 µs | Left rotation  |
| Stop    |     1500 µs | Stop command   |
| Right   |     1440 µs | Right rotation |

The actual stop point and rotational speed depend on individual servo calibration.

### Base Failsafe

A command-refresh timeout is implemented to prevent indefinite base rotation if communication is interrupted.

| Parameter          |  Value |
| ------------------ | -----: |
| Heartbeat Interval | 100 ms |
| Failsafe Timeout   | 350 ms |

The dashboard periodically refreshes the active base command. If the ESP32 does not receive a new command within the timeout period, the firmware issues a stop command.

The base also stops when:

- The WebSocket client disconnects.
- The Wi-Fi connection is lost while the base is moving.
- The user releases the rotation control.
- The browser loses focus or becomes hidden.

## 7. WebSocket Command Protocol

The dashboard communicates with the ESP32 using text-based WebSocket messages.

### Supported Commands

| Command        | Description        |
| -------------- | ------------------ |
| `BASE:L`       | Rotate base left   |
| `BASE:R`       | Rotate base right  |
| `BASE:S`       | Stop base rotation |
| `J1:<angle>`   | Set Joint 1 target |
| `J2:<angle>`   | Set Joint 2 target |
| `J3:<angle>`   | Set Joint 3 target |
| `J4:<angle>`   | Set Joint 4 target |
| `GRIP:<angle>` | Set gripper target |

Example commands:

```text
BASE:L
BASE:S
J1:165
J2:140
J3:45
J4:90
GRIP:75
```

Incoming positional commands are constrained to the calibrated operating limits before being applied.

## 8. Power Distribution Architecture

The manipulator uses an external power distribution architecture to supply the servo actuators independently of the ESP32's onboard regulator.

### Power System Configuration

- 3S Li-ion battery supply.
- Two buck converters for distributed servo power.
- Regulated 6 V servo supply rails.
- Common-ground reference between the ESP32 and servo control electronics.
- 1000 µF electrolytic capacitors for bulk decoupling.
- 0.1 µF ceramic capacitors for high-frequency noise decoupling.
- Custom perfboard-based wiring and soldered interconnections.

### Power Management Considerations

Servo motors can produce substantial transient current demands during acceleration, mechanical loading, and simultaneous movement.

The dual-converter architecture distributes the servo loads across separate power branches to reduce the current demand placed on an individual converter.

Bulk and high-frequency decoupling capacitors help reduce supply fluctuations and electrical noise.

**Electrical considerations:**

- Servo power is supplied through external regulated power rails.
- ESP32 and servo grounds share a common reference.
- Separate buck converter positive outputs are not directly connected together.
- Converter current ratings and wiring capacity must be sufficient for the connected servo loads.
- Capacitors support transient response and noise suppression but do not increase the buck converter's continuous current rating.

## 9. Engineering Challenges and Optimisation

Development of the V1 prototype involved addressing several practical robotics and embedded-system challenges.

### Actuator Control

- Servo jitter and unintended actuator movement.
- PWM signal stability.
- Angular calibration and mechanical travel constraints.
- Independent incremental motion control.

### Power Electronics

- Voltage sag under simultaneous actuator loading.
- Transient current demand.
- Power distribution between multiple servo groups.
- Supply decoupling and common-ground referencing.

### Mechanical Integration

- Joint stability under gravitational loading.
- Actuator holding torque limitations.
- Link-length-dependent torque requirements.
- Mechanical loading caused by distal actuator and end-effector mass.

### Torque Considerations

The torque requirement at a joint depends on the applied force and its perpendicular distance from the rotational axis.

[
\tau = F \times r
]

For a point mass under gravity:

[
\tau = m g r
]

where:

- (\tau) = Joint torque (N·m)
- (m) = Payload mass (kg)
- (g) = Gravitational acceleration (m/s²)
- (r) = Perpendicular moment arm (m)

These relationships are important for evaluating actuator torque requirements, link geometry, and payload limitations.

## 10. Repository Structure

```text
esp32-6-servo-robotic-manipulator/
│
├── README.md
│
├── firmware/
│   └── robotic_arm.ino
│
├── web_interface/
│   └── dashboard.html
│
├── hardware/
│   ├── wiring_diagram/
│   └── power_distribution.md
│
├── images/
│   ├── robotic_arm.jpg
│   ├── electronics.jpg
│   └── web_dashboard.jpg
│
└── docs/
    └── development_roadmap.md
```

The dashboard is currently embedded in the firmware source. A separate dashboard file can be added for documentation and easier interface maintenance.

## 11. Installation and Setup

### Requirements

- Arduino IDE.
- ESP32 board support package.
- ESP32Servo library.
- WebSocketsServer library.
- ESP32 development board.

### Configuration

1. Clone or download this repository.
2. Open `firmware/robotic_arm.ino` in Arduino IDE.
3. Install the required libraries.
4. Configure the Wi-Fi credentials:

```cpp
const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";
```

5. Verify the GPIO configuration and calibrated servo limits.
6. Select the appropriate ESP32 board and COM port.
7. Upload the firmware.
8. Open the Serial Monitor at 115200 baud.
9. Obtain the ESP32 IP address from the Serial Monitor.
10. Connect a device on the same Wi-Fi network and enter the IP address in a browser.

The robotic manipulator control dashboard should now be accessible.

**Safety:** Test the arm with adequate mechanical clearance and a current-capable power supply. Keep hands clear of moving joints, and verify servo directions and mechanical limits before applying payloads.

## 12. Development Roadmap – V2

The next development phase will focus on advancing the manipulator from manual joint control towards coordinated and intelligent robotic manipulation.

### Planned Improvements

- Forward Kinematics (FK).
- Inverse Kinematics (IK).
- Cartesian end-effector positioning (X, Y, Z).
- Coordinated multi-axis motion control.
- Trajectory generation and motion planning.
- Automated pick-and-place operations.
- Improved mechanical rigidity and positioning accuracy.
- Integration of computer vision for object detection and manipulation.

## 13. Current Project Status

**V1 – Functional Prototype**

The current implementation demonstrates:

- Wireless control of six servo actuators.
- ESP32-based embedded motion control.
- Custom WebSocket-powered control dashboard.
- Incremental positional servo movement.
- Continuous bidirectional base rotation.
- Software-calibrated actuator limits.
- Distributed servo power architecture.

V1 establishes the initial hardware and software foundation for further development towards kinematic control, coordinated motion planning, and automated robotic manipulation.

---

## Author Jeffin G Joseph

Developed as an independent robotics engineering project, exploring embedded control systems, electromechanical integration, power electronics, and robotic manipulation.

**Technologies:** ESP32 · C++ · Arduino Framework · Wi-Fi · WebSockets · PWM · HTML · CSS · JavaScript · Mechatronics

---

*This repository documents the V1 development and implementation of the robotic manipulator. Features listed under the development roadmap are planned enhancements and are not represented as completed functionality.*
