# dev-datascience

Shared local data science environment for anything under `~/dev`, replacing the
Databricks notebook environment on the business laptop.

This is **not** a project — it's the one Python environment + kernel you point
any `.ipynb` file at, no matter which folder in `~/dev` the notebook lives in.

## What's installed

- Python 3.12 (managed by `uv`, isolated from the system Python)
- Data: `pandas`, `numpy`, `scipy`, `openpyxl`
- ML/stats: `scikit-learn`, `statsmodels`
- Viz: `matplotlib`, `seaborn`, `plotly`
- Notebooks: `jupyterlab`, `ipykernel`

## One-time setup (already done on this machine)

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh   # installs uv
cd ~/dev/environment_setup
uv sync                                            # installs Python + all packages
uv run python -m ipykernel install --user --name dev-datascience --display-name "Python (dev-datascience)"
```

The last command registers a Jupyter kernel named **"Python (dev-datascience)"**
that shows up in JupyterLab or VS Code from anywhere on the machine — it isn't
tied to this folder.

## Day to day usage

### Option A — JupyterLab in the browser

```bash
cd ~/dev/environment_setup
uv run jupyter lab
```

This opens JupyterLab at `localhost:8888`. Use the file browser to navigate to
any notebook anywhere under `~/dev` (or open a fresh one), and pick the
**"Python (dev-datascience)"** kernel from the kernel picker.

### Option B — VS Code

1. Install the "Jupyter" extension (and "Python" extension) in VS Code.
2. Open any `.ipynb` file, anywhere under `~/dev`.
3. Click "Select Kernel" (top right) → "Jupyter Kernel..." → **Python (dev-datascience)**.

## Adding a new library

```bash
cd ~/dev/environment_setup
uv add <package-name>
```

This updates `pyproject.toml` / `uv.lock` here and installs into the shared
environment — no need to touch anything in your other project folders.

## Verifying the setup works

`sample_notebook.ipynb` in this folder imports the core libraries and renders
a plot. Run it (via JupyterLab or VS Code, kernel "Python (dev-datascience)")
to confirm everything works.
