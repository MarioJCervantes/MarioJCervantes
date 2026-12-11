<img src="banner.jpg" alt="The DX1 hexarotor in an aircraft hangar, blending into the Moon with Earth beyond it" width="100%">

# Mario J. Cervantes

**Guidance, navigation and control engineer.** I build aerial robots that know where they are
when GPS can't tell them. Next, I'm taking that autonomy to spacecraft, far from Earth.

### What I work on

- **GPS-denied navigation:** UWB multilateration, LiDAR–inertial odometry, sensor fusion into the ArduPilot EKF3
- **Flight control:** Newton–Euler modeling, adaptive sliding mode control, fully actuated multirotors
- **Validation:** Vicon and OptiTrack ground truth, software- and hardware-in-the-loop testing

### Featured

| Repository | What it shows |
|---|---|
| [**gnc-portfolio**](https://github.com/MarioJCervantes/gnc-portfolio) | MATLAB and C++ that reproduce every model in my test reports: UWB navigation, a fully actuated hexarotor with adaptive sliding mode control, trajectory scoring against Vicon, a swarm frame and a 6-DOF underwater vehicle. 21 automated checks. |
| [**dx1-uwb-indoor-navigation**](https://github.com/AirDX/dx1-uwb-indoor-navigation-FRA) | The DX1 hexarotor I designed and built: UWB indoor positioning turned into GPS for ArduPilot so it flies without satellites, and a time-of-flight-guided camera gimbal that logs every inspection photo with its position. Teensy 4.1/4.0, MAVLink, flight-tested in France. |
| [**airdx-autonomous-inspection**](https://github.com/AirDX/airdx-autonomous-inspection) | The software of my company's aircraft-inspection drone: ROS waypoint guidance and PX4/ArduPilot offboard control in Gazebo, LiDAR mapping, YOLO perception, and a three.js dashboard that places every inspection photo on the aircraft. Built with the engineers I hired at AIRDX. |
| [**tilted-hexarotor-simscape**](https://github.com/MarioJCervantes/tilted-hexarotor-simscape) | Tilted-motor hexarotor from my research stay at CNRS Heudiasyc (France, 2023): Simscape Multibody model from CAD, PD and adaptive sliding mode control, and the Raspberry Pi + Navio2 ROS stack I integrated and tested, with OptiTrack motion capture and measured rotor thrust. |
| **Smart deposit box** *(private, security-sensitive)* | Embedded product I conceived and funded: STM32F769 with FreeRTOS, a TouchGFX touch interface, fingerprint authentication and Wi-Fi. Firmware by José Varela. |

### Vehicles behind the code

| Vehicle | Where | Problem |
|---|---|---|
| [DX1 hexarotor](https://github.com/AirDX/dx1-uwb-indoor-navigation-FRA) | AIRDX: Airstar hangar (France) and A320 maintenance hangar | Navigating beside a fuselage with UWB instead of GPS |
| [Tilted-motor hexarotor](https://github.com/MarioJCervantes/tilted-hexarotor-simscape) | CNRS Heudiasyc, France | Rejecting disturbances without tilting the body |
| DX1-mini | Tec de Monterrey | LiDAR–inertial navigation scored against Vicon |
| 24-drone swarm, Stage 1 | VantTec | One shared frame and layered safety for many vehicles |
| Underwater vehicle | VantTec, RoboSub 2026 | 6-DOF model and adaptive control |
### Toolbox

C/C++, Python, MATLAB/Simulink, ROS 2, MAVROS, ArduPilot, Eigen, Gazebo,
Jetson Orin Nano, Pixhawk 6C, Cube Orange, Teensy 4.x

### Background

- **Founder:** co-founder and CEO of [AIRDX Technologies](https://github.com/AirDX), autonomous drones for aircraft inspection. Premio Tecnos Nuevo León 4.0 (2024 edition); featured on *Shark Tank México*, Season 8.
- **Research:** implemented and flight-validated an adaptive sliding mode controller on a tilted-motor hexarotor at CNRS Heudiasyc (France); co-author, ISARC 2025, Purdue University, with our project image chosen as the proceedings cover; research at Hanyang University (Korea).
- **Industry:** two decades of engineering with GE, Halliburton, Schlumberger, Dematic and Philip Morris International, across the US, Mexico, Latin America, Europe and Asia.
- **Next:** spacecraft guidance, navigation and control.

📫 mxcervantes7@gmail.com
