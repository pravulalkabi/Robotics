# HW2 SO-100 Tutorial — Installation Guide (Linux & Windows)

## Prerequisites

- Any virtual environment (uv / conda / venv) works. We demonstrate the setup with **uv**, the same package manager used in the other homeworks: https://github.com/astral-sh/uv
- **Python 3.12** tested and recommended. Create the environment with the version pinned (see below) — on recent distributions the default `python3` may already be a newer release for which `mujoco` wheels are not available yet.
- **pip** (usually bundled with Python).
- **Git** (for downloading the repository).

**For Linux (Ubuntu/Debian):**
OpenGL / EGL drivers are needed by MuJoCo's viewer. They should already be installed, but you can explicitly install them with:
`sudo apt install libegl1-mesa-dev libgl1-mesa-dri libglvnd-dev`

**For Windows:**
Make sure `python` and `pip` are available in PowerShell (test with `python --version`). If not, add Python to your system PATH.

---

## 1. Create & Activate a Virtual Environment
We recommend using a separate virtual environment for each homework. From the root directory of the repository:

**With uv (recommended, same workflow as in the other homeworks):**

**Linux (Bash):**
`uv venv --python 3.12`
`source .venv/bin/activate`

**Windows (PowerShell):**
`uv venv --python 3.12`
`.venv\Scripts\Activate.ps1`

> **Tip:** Every time you open a new terminal, re-activate with `source .venv/bin/activate` (Linux) or `.venv\Scripts\Activate.ps1` (Windows).

**With plain venv (alternative):**

Make sure a Python 3.12 interpreter is available on your system (`python3.12 --version` on Linux, `py -3.12 --version` on Windows). Then create the environment with the version pinned explicitly:

**Linux (Bash):**
`python3.12 -m venv .venv`
`source .venv/bin/activate`

**Windows (PowerShell):**
`py -3.12 -m venv .venv`
`.venv\Scripts\Activate.ps1`

> **Tip:** If you get an execution policy error on Windows, run: `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned`

**Installing Virtual Environment in Desktops at CAB H56 & H57:**
For those who use the lab computers. The personal drive only has 10 GB space. The virtual environment requires 7-8 GB space. A viable solution is to install the venv in the /tmp folder (16 GB) and put your own code in the personal drive. You can write a bash script to install the venv and run it every time you log into a lab computer to restore the venv in /tmp.

---

## 2. Install the Package and Dependencies

Install the requirements and then the local `so101_gym` package in editable (development) mode — this automatically pulls in all required libraries:

`uv pip install -r hw2_robot_control_mdps/requirements.txt`
`uv pip install -e hw2_robot_control_mdps`

(If you created your environment with plain venv, use `pip install -r hw2_robot_control_mdps/requirements.txt` and `pip install -e hw2_robot_control_mdps` instead.)

### What Gets Installed

| Package             | Purpose                                        |
|---------------------|------------------------------------------------|
| `mujoco`            | Physics simulation engine + built-in viewer     |
| `gymnasium`         | RL environment API (used by `SO100TrackEnv`)    |
| `stable-baselines3` | RL algorithms (PPO) for training & evaluation   |
| `tensorboard`       | Training log visualization                      |

---

## 3. Verify the Installation

Quick smoke test — this should open the MuJoCo viewer with the SO-100 robot arm. Run it from the `hw2_robot_control_mdps/` directory:

**Linux & Windows:**
`python scripts/interactive.py`

If a 3D viewer window opens showing the robot, everything is working. You can interact with the environment using:
- **Rotate:** Click and drag
- **Zoom:** Scroll wheel
- **Pan:** Shift + click and drag

Close the viewer window to exit.

---

## 4. Available Scripts

| Script                    | Description                                  | Command                          |
|---------------------------|----------------------------------------------|----------------------------------|
| `scripts/interactive.py`  | Launch the MuJoCo viewer to inspect the robot | `python scripts/interactive.py`  |
| `scripts/train.py`        | Train a PPO agent (16 parallel envs)          | `python scripts/train.py`        |
| `scripts/evaluate_rand_targets.py`     | Evaluate a trained policy in the viewer       | `python scripts/evaluate_rand_targets.py`     |

---

## 5. Monitor Training

Either in real-time or after training is finished, you can visualize metrics with TensorBoard:

**Linux & Windows:**
`tensorboard --logdir logs/ --port 6006`

Then open http://localhost:6006 in your browser.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `mujoco` installation fails / no wheel found for your Python version | Your environment is probably running a Python newer than 3.12. Recreate the venv with the version pinned: `uv venv --python 3.12` (or `python3.12 -m venv .venv`). |
| `ModuleNotFoundError: No module named 'mujoco'` | Make sure your venv is activated and you ran `uv pip install -r requirements.txt`. |
| MuJoCo viewer doesn't open / EGL errors *(Linux)* | Install Mesa/EGL drivers: `sudo apt install libegl1-mesa-dev libgl1-mesa-dri libglvnd-dev` |
| `ERROR: could not create window` *(Linux)* | `export LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libstdc++.so.6` |
| Viewer window is black *(Windows)* | Update your system GPU drivers. |
| `ModuleNotFoundError: No module named 'env'` | Run scripts from the `hw2_robot_control_mdps/` directory, or make sure `PYTHONPATH=.` is set. Also check you ran `uv pip install -e .` |
| `python` not found *(Windows)* | Use `python3` instead, or add Python to your system PATH. |
| `pip install` fails *(Windows)* | Make sure the venv is activated (`.venv\Scripts\Activate.ps1`). |
