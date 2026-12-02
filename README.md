# JupyterLab Setup and Usage

This guide explains how to install JupyterLab in a dedicated environment and use it with individual Python project environments.

## 1. Architecture

JupyterLab is installed once in a shared environment.

Each project has its own virtual environment and registered Jupyter kernel.

```text
User
│
├── .venvs/
│   └── jupyter/             # Shared JupyterLab environment
│
└── Projects/
    └── my_project/
        ├── .venv/           # Project dependencies
        ├── notebooks/
        │   └── exploration.ipynb
        └── src/
```

## 2. Install JupyterLab

Install JupyterLab only once on each operating system.

### Windows (PowerShell)

```powershell
# Create the shared environment
py -m venv "$env:USERPROFILE\.venvs\jupyter"

# Install JupyterLab
& "$env:USERPROFILE\.venvs\jupyter\Scripts\python.exe" -m pip install --upgrade pip
& "$env:USERPROFILE\.venvs\jupyter\Scripts\python.exe" -m pip install jupyterlab
```

### Linux (Bash)

```bash
# Create the shared environment
python3 -m venv "$HOME/.venvs/jupyter"

# Install JupyterLab
"$HOME/.venvs/jupyter/bin/python" -m pip install --upgrade pip
"$HOME/.venvs/jupyter/bin/python" -m pip install jupyterlab
```

## 3. Configure a Project

Run these commands separately for each Python project.

### Windows (PowerShell)

```powershell
# Activate the project environment
.\.venv\Scripts\Activate.ps1

# Install the Jupyter kernel
python -m pip install ipykernel

# Register the project kernel
python -m ipykernel install --user --name my-project --display-name "Python (my_project)"
```

### Linux (Bash)

```bash
# Activate the project environment
source .venv/bin/activate

# Install the Jupyter kernel
python -m pip install ipykernel

# Register the project kernel
python -m ipykernel install --user --name my-project --display-name "Python (my_project)"
```

Replace `my-project` and `my_project` with your project's identifier.

## 4. Run a Notebook

Open a terminal in the project root directory.

### Windows (PowerShell)

```powershell
# Open the notebook in JupyterLab
& "$env:USERPROFILE\.venvs\jupyter\Scripts\jupyter-lab.exe" notebooks/exploration.ipynb
```

### Linux (Bash)

```bash
# Open the notebook in JupyterLab
"$HOME/.venvs/jupyter/bin/jupyter-lab" notebooks/exploration.ipynb
```

## 5. Select the Project Kernel

Inside JupyterLab:

1. Open the notebook.
2. Select the kernel menu.
3. Choose `Python (my_project)`.
4. Run a notebook cell.

Make sure the selected kernel belongs to the project's `.venv`.

## 6. Verify the Kernel

Run this code inside a notebook cell:

```python
import sys
import os

print("Python executable:", sys.executable)
print("Python version:", sys.version)
print("Working directory:", os.getcwd())
```

The Python executable should point to the project's virtual environment.

**Windows example:**

```text
my_project\.venv\Scripts\python.exe
```

**Linux example:**

```text
my_project/.venv/bin/python
```

## 7. Execute a Notebook from CLI

To execute all notebook cells without opening the browser:

### Windows (PowerShell)

```powershell
& "$env:USERPROFILE\.venvs\jupyter\Scripts\jupyter.exe" nbconvert --to notebook --execute notebooks/exploration.ipynb --output executed_exploration.ipynb
```

### Linux (Bash)

```bash
"$HOME/.venvs/jupyter/bin/jupyter" nbconvert --to notebook --execute notebooks/exploration.ipynb --output executed_exploration.ipynb
```

The executed notebook is saved separately. The original file remains unchanged.

## 8. Useful Commands

| Command | Description |
|---|---|
| `jupyter-lab` | Start JupyterLab |
| `jupyter kernelspec list` | List registered kernels |
| `jupyter kernelspec uninstall my-project` | Remove a registered kernel |
| `python -m pip list` | List installed project packages |

## Important Notes

- Install JupyterLab only in the shared Jupyter environment.
- Install `ipykernel` in each project environment.
- Register a separate kernel for every project.
- Install project dependencies inside that project's `.venv`.
- Keep notebooks in the `notebooks/` directory.
- Keep application logic and reusable code in `src/`.
- Do not commit virtual environments to Git.
