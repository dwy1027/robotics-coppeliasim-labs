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

## Notes added later by dwy1027

This repository is a university course project for Robotics, Language and Planning at Universitat Autònoma de Barcelona (UAB). The work was done as team coursework.

### Overview

The files record the course sessions: CoppeliaSim scenes (`.ttt`), Jupyter notebooks, figures, and a few demonstration videos. The original session folders (`exercise2.ttt` and `exercise3` through `exercise10`) remain at the repository root. A `labs/` tree groups the same material by topic, from environment setup through 3D arm modeling. Guided class notebooks and later exercise variants are both present.

The coursework covers:

- Planar robot modeling in CoppeliaSim (`exercise2.ttt`, `labs/02-planar-robot-modeling`).
- Denavit–Hartenberg forward kinematics for 2-link and 3-link planar manipulators, written with NumPy and SymPy (`exercise3`, `labs/03-denavit-hartenberg-kinematics`).
- Connecting Jupyter to CoppeliaSim: a planar robot scene, a SCARA with a prismatic manipulator, the legacy `sim` remote API, and a ZeroMQ remote API workshop (`exercise4`, `labs/04-scara-remote-api`).
- Inverse kinematics for a SCARA with a suction-cup manipulator and pick-and-place (`exercise5`, `labs/05-inverse-kinematics-pick-place`).
- Computer vision with a CoppeliaSim vision sensor and OpenCV, then YOLO detection used with the SCARA scene (`exercise6`, `labs/06-industrial-computer-vision`). One notebook loads YOLOv5 through PyTorch Hub; others load YOLOv8 with Ultralytics.
- Four-axis SCARA kinematics and suction pick-and-place with tool orientation (`exercise7`, `labs/07-scara-orientation-control`).
- Anthropomorphic-arm DH modeling, inverse kinematics with SymPy `nsolve`, and workspace plots (`exercise8`, `labs/09-anthropomorphic-kinematics`).
- Poppy Ergo Jr simulation: motor control, pick-and-place of a red cube, and a tic-tac-toe scene (`exercise9`, `labs/10-poppy-ergo-jr-digital-twin`).
- Mobile robots: differential-drive motion, a three-wheel omnidirectional robot, and a Follow-the-Carrot maze notebook (`exercise10`, `labs/08-mobile-robot-navigation`).
- 3D arm modeling from an OBJ/MTL mesh and a CoppeliaSim scene (`labs/11-3d-arm-modeling`).

### Tech stack

- CoppeliaSim
- Python
- Jupyter / JupyterLab
- NumPy
- SymPy
- Matplotlib
- OpenCV (`opencv-python`)
- Plotly (workspace plots in several kinematics notebooks)
- pandas (YOLO detection tables)
- PyTorch (YOLOv5 via `torch.hub` in `exercise6/e62/using yolo.ipynb`)
- Ultralytics YOLO (YOLOv8 notebooks)
- CoppeliaSim legacy remote API (`import sim`; notebooks ask for `sim.py`, `simConst.py`, and `remoteapi.dll` or `remoteApi.dll` beside the notebook)
- ZeroMQ remote API (`zmqRemoteApi` in `labs/04-scara-remote-api/assets/Taller zeroMQ CoppeliaSim.ipynb`)

`requirements.txt` lists numpy, sympy, matplotlib, opencv-python, scipy, jupyterlab, ultralytics, pyzmq, cbor2, and coppeliasim-zmqremoteapi-client. pandas, Plotly, and PyTorch are imported by notebooks and are not listed in that file.

### How to run

1. Install CoppeliaSim and Python.
2. From the repository root, install the packages listed in `requirements.txt`:

   ```
   python -m pip install -r requirements.txt
   ```

   Install pandas, Plotly, and PyTorch as well when running the notebooks that import them.
3. Start JupyterLab:

   ```
   jupyter lab
   ```

4. Kinematics-only notebooks, such as the Denavit–Hartenberg notebook in `exercise3`, can be opened and executed directly. They load figure files from the same folder.
5. Notebooks that control a simulation need the matching `.ttt` scene open in CoppeliaSim:
   - Most of these notebooks use the legacy remote API and call `sim.simxStart` on `127.0.0.1`, usually port `19999`. The scene must be in Play before the notebook connects. Several notebooks state that `sim.py`, `simConst.py`, and the native remote API library must sit in the same folder as the notebook. Those client files are not stored in this repository; they come from the CoppeliaSim installation.
   - The ZeroMQ workshop notebook imports `zmqRemoteApi`, creates `RemoteAPIClient()` (localhost, port 23000 by default), and obtains the `sim` object. Its comments say the Python client can be copied from the CoppeliaSim `programming/zmqRemoteApi/clients/python` folder if it is not already on the Python path.
6. YOLO notebooks load pretrained weights (`yolov8n.pt`, `yolov8l.pt`, or YOLOv5 through PyTorch Hub). Keep local images such as `bus.jpg` next to the notebook when a cell uses a relative path.
7. Lab 11 has no notebook. Open `labs/11-3d-arm-modeling/3DARM ROBOT/2 brazo3D.ttt` in CoppeliaSim and inspect the mesh files in the same folder.

Demonstration videos and a workspace image are listed in `demos/README.md` and in some `labs/*/demos/` folders.

### References

- Coppelia Robotics, CoppeliaSim. https://www.coppeliarobotics.com/
- CoppeliaSim User Manual. https://manual.coppeliarobotics.com/
- CoppeliaSim Remote API overview. https://manual.coppeliarobotics.com/en/remoteApiOverview.htm
- CoppeliaSim ZeroMQ remote API. https://manual.coppeliarobotics.com/en/zmqRemoteApiOverview.htm
- CoppeliaRobotics/zmqRemoteApi. https://github.com/CoppeliaRobotics/zmqRemoteApi
- E. Rohmer, S. P. N. Singh, and M. Freese, "V-REP: A versatile and scalable robot simulation framework," 2013 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS). https://ieeexplore.ieee.org/document/6696520
- J. Denavit and R. S. Hartenberg, "A Kinematic Notation for Lower-Pair Mechanisms Based on Matrices," Journal of Applied Mechanics, vol. 22, no. 2, pp. 215-221, 1955. https://doi.org/10.1115/1.4011045
- J. J. Craig, Introduction to Robotics: Mechanics and Control, 4th ed. Pearson, 2018. https://books.google.com/books/about/Introduction_to_Robotics.html?id=JblZuwAACAAJ
- Python documentation. https://docs.python.org/3/
- Project Jupyter. https://jupyter.org/
- NumPy documentation. https://numpy.org/doc/
- SymPy documentation. https://docs.sympy.org/latest/index.html
- Matplotlib documentation. https://matplotlib.org/stable/
- OpenCV documentation. https://docs.opencv.org/
- pandas documentation. https://pandas.pydata.org/docs/
- Plotly for Python. https://plotly.com/python/
- PyTorch documentation. https://pytorch.org/docs/stable/index.html
- Ultralytics documentation. https://docs.ultralytics.com/
- Ultralytics YOLOv5. https://github.com/ultralytics/yolov5
