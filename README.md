# Robotics and CoppeliaSim Labs

Coursework and simulation exercises from the Robotics, Language and Planning course at Universitat Autònoma de Barcelona. The repository covers robot modeling, Denavit–Hartenberg kinematics, CoppeliaSim remote APIs, inverse kinematics, computer vision, and mobile-robot navigation.

English summary: this is a collection of Jupyter notebooks, CoppeliaSim scenes, and a few demonstration recordings. Several notebooks keep the original Spanish or Catalan assignment text. Guided course material and later exercise variants are both included; they are not claimed to be equivalent independent implementations.

## What is included

- [Environment setup](labs/01-environment-setup/) — CoppeliaSim, Python, and Jupyter.
- [Planar robot modeling](labs/02-planar-robot-modeling/) — Revolute joints, links, and end-effector frames.
- [Denavit–Hartenberg kinematics](labs/03-denavit-hartenberg-kinematics/) — Homogeneous transforms and planar forward kinematics.
- [SCARA remote control](labs/04-scara-remote-api/) — Python control of CoppeliaSim, including legacy and ZeroMQ APIs.
- [Inverse kinematics and suction](labs/05-inverse-kinematics-pick-place/) — Target poses and suction pick-and-place.
- [Industrial computer vision](labs/06-industrial-computer-vision/) — Camera frames, OpenCV, and YOLO inference.
- [SCARA orientation control](labs/07-scara-orientation-control/) — Four-axis transforms and tool orientation.
- [Mobile robot navigation](labs/08-mobile-robot-navigation/) — Differential and omnidirectional motion, plus path tracking.
- [Anthropomorphic kinematics](labs/09-anthropomorphic-kinematics/) — Articulated-arm transforms and inverse kinematics.
- [Poppy Ergo Jr digital twin](labs/10-poppy-ergo-jr-digital-twin/) — Simulated pick-and-place and tic-tac-toe manipulation.
- [3D arm modeling](labs/11-3d-arm-modeling/) — Imported mesh geometry and a robot scene.

## Tech stack

- Python 3, JupyterLab, NumPy, SymPy, Matplotlib, SciPy
- OpenCV and Ultralytics YOLO for the vision labs
- CoppeliaSim scenes (`.ttt`) and the legacy remote API or ZeroMQ remote API
- Optional demonstration videos stored with Git LFS

Install the Python packages with:

```bash
python -m pip install -r requirements.txt
```

## How to run

1. Install [CoppeliaSim](https://www.coppeliarobotics.com/) and a Python 3 virtual environment.
2. Install the packages above and start JupyterLab with `jupyter lab`.
3. Open the matching `.ttt` scene in CoppeliaSim and press play.
4. Open the notebook from the same lab folder so relative image and scene paths resolve.
5. Legacy notebooks that `import sim` need `sim.py`, `simConst.py`, and the native remote API library from the CoppeliaSim install, placed beside the notebook. Enable the legacy remote API server, often on port 19999.
6. ZeroMQ notebooks need the API package that matches their imports. Older `zmqRemoteApi` imports may need migration to `coppeliasim-zmqremoteapi-client`.
7. YOLO notebooks may download model weights on first run. Review the Ultralytics license and use a local image when needed.

Clone with Git LFS if you want the demonstration videos:

```bash
git lfs install
git clone https://github.com/dwy1027/robotics-coppeliasim-labs.git
```

## Status

This is archived coursework. Notebooks were saved without stored outputs. Simulator runs, hardware, and end-to-end assignment grading have not been revalidated in this repository. Some notebooks are incomplete variants kept for comparison. See the lab folders and [demo index](demos/README.md) for what is actually present.

## Credits

UAB Robotics, Language and Planning coursework and instructor-provided examples. Third-party simulator assets remain subject to their respective terms. This repository does not include a license file because it contains course material.
