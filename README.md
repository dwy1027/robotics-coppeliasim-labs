# Robotics and CoppeliaSim Labs

Academic robotics portfolio from the Robotics, Language and Planning course at Universitat Autònoma de Barcelona. Covers robot modeling, kinematics, simulation APIs, perception and mobile navigation. Includes guided course material and exercise variants; not all files represent independent implementations.

## Lab index

- [Environment setup](labs/01-environment-setup/) — Install CoppeliaSim, Python and Jupyter.
- [Planar robot modeling](labs/02-planar-robot-modeling/) — Inspect revolute joints, links and end-effector frames.
- [Denavit–Hartenberg kinematics](labs/03-denavit-hartenberg-kinematics/) — Derive homogeneous transformations and planar forward kinematics.
- [SCARA remote control](labs/04-scara-remote-api/) — Connect Python to CoppeliaSim; explore prismatic motion and legacy and ZeroMQ APIs.
- [Inverse kinematics and suction](labs/05-inverse-kinematics-pick-place/) — Solve target poses and control suction pick-and-place.
- [Industrial computer vision](labs/06-industrial-computer-vision/) — Explore camera frames, OpenCV processing and YOLO inference.
- [SCARA orientation control](labs/07-scara-orientation-control/) — Explore four-axis transformations and tool orientation.
- [Mobile robot navigation](labs/08-mobile-robot-navigation/) — Explore mobile robot motion, omnidirectional wheels and path tracking.
- [Anthropomorphic kinematics](labs/09-anthropomorphic-kinematics/) — Model articulated arm transforms and inverse kinematics.
- [Poppy Ergo Jr digital twin](labs/10-poppy-ergo-jr-digital-twin/) — Explore simulated pick-and-place and tic-tac-toe manipulation.
- [3D arm modeling](labs/11-3d-arm-modeling/) — Inspect imported mesh geometry and a robot simulation scene.

## Setup

Install CoppeliaSim and Python in a virtual environment. Run `python -m pip install -r requirements.txt` and `jupyter lab`. Legacy notebooks importing `sim` need the matching official legacy remote API Python bindings and native library from the simulator distribution, placed beside the notebook; enable the corresponding server (often port 19999). ZeroMQ notebooks require the API version matching their imports; older `zmqRemoteApi` imports may need migration. Open the matching `.ttt` scene before executing cells. YOLO may download weights; review its license and use a local image when needed.

## Validation

Notebooks were parsed and saved without stored outputs; simulator and physical hardware execution have not been verified. See individual lab folders.

## Demonstrations

See [demo index](demos/README.md).

## Credits

UAB Robotics, Language and Planning coursework and instructor-provided examples; retain original notices. Third-party simulator assets remain subject to their respective terms.
