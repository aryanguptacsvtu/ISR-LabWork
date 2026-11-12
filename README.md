# ISR Lab Work

A collection of practical Intelligent Systems and Robotics laboratory
experiments implemented in Python. The repository demonstrates path planning,
simulation, computer vision, speech interaction, and neural-network-based
control through standalone scripts and Jupyter notebooks.

## Experiments

| Experiment | Focus |
| --- | --- |
| [EXP1](./EXP1/) | Path planning and graph-based navigation |
| [EXP2](./EXP2/) | PID Control|
| [EXP3](./EXP3/) | 1D EKF SLAM |
| [EXP4](./EXP4/) | Robot Navigation (Q-learning) |
| [EXP5](./EXP5/) | Object Detection using OpenCV |
| [EXP6](./EXP6/) | Voice Command Recognition |
| [EXP7](./EXP7/) | Gesture Rcognition using OpenCV |
| [EXP8](./EXP8/) | Neural Network-based Robot Control |
| [EXP9](./EXP9/) | 1D Robot Localization |
| [EXP10](./EXP10/) | Robot Soccer Simulation |

## Tools and techniques

- **Python:** NumPy, Matplotlib, and standard-library modules
- **Simulation:** Pygame
- **Computer vision:** OpenCV
- **Deep learning:** PyTorch
- **Speech processing:** SpeechRecognition and pyttsx3
- **Graph processing:** NetworkX
- **Notebook environment:** Jupyter Notebook

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/aryanguptacsvtu/ISR-LabWork.git
cd ISR-LabWork
```

### 2. Create an environment

```bash
python -m venv .venv
```

Activate it:

**Windows PowerShell**

```powershell
.venv\Scripts\Activate.ps1
```

**macOS/Linux**

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Run an experiment

Run a script from its experiment directory:

```bash
cd EXP3
python experiment3.py
```

For notebook-based work, start Jupyter from the repository root:

```bash
jupyter notebook
```

Then open a notebook under `EXP1/` or `EXP5/`.

## Repository structure

```text
ISR-LabWork/
├── EXP1/                    # Path planning and notebook experiments
├── EXP2/                    # PID Control
├── EXP3/                    # 1D EKF SLAM
├── EXP4/                    # Robot Navigation (Q-learning)
├── EXP5/                    # Object Detection using OpenCV
├── EXP6/                    # Voice Command Recognition
├── EXP7/                    # Gesture Rcognition using OpenCV
├── EXP8/                    # Neural Network-based Robot Control
├── EXP9/                    # 1D Robot Localization
├── EXP10/                   # Robot Soccer Simulation
├── requirements.txt         # Python dependencies
└── README.md
```

## Notes

- Run each script from its own experiment directory when it uses relative paths.
- Experiments that use a camera or microphone require the relevant device
  permissions and hardware.
- Pygame experiments require a graphical desktop session.
- PyTorch installation can vary by operating system and hardware. For GPU
  support, consult the official PyTorch installation instructions.
- The notebooks and scripts are independent demonstrations; outputs may vary
  with library versions and available hardware.
