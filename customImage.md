# User guide: Python environments in JupyterHub

> **⚠ Deprecated — CLIP cluster upgraded.** This guide is **no longer accurate** and should **not** be followed. The CLIP cluster has been upgraded and the Singularity/JupyterHub workflow described here is obsolete. Please follow the official CLIP documentation for up-to-date instructions.

## Getting started

To start JupyterHub with your custom Singularity image:

1. Go to [https://jupyterhub.vbc.ac.at/hub/home](https://jupyterhub.vbc.ac.at/hub/home)
2. Check **"JupyterLab based on custom Singularity image"** in the dropdown at the top
3. Enter the absolute path to your image. Images are stored at:

   ```text
   /eos/vbc/group/darkmatter/experiments/danae/jupyter_images
   ```

   The latest image (as of 23.10.26) is `jupyter-danae:1.0b3`.
4. Enter your needed resources (CPU and RAM) and time
5. Start your JupyterHub session

> **Important:** All commands in this guide must be run **inside the container** (from the JupyterHub terminal or an Apptainer/Singularity shell inside the container). Do **not** run them on the login node. A login-node environment may contain packages compiled against a different operating system and glibc version, which will cause errors inside the container.

Once your session is running, continue with the rest of this guide to set up your Python environment.

## Overview

The JupyterHub container provides Python 3.12 and `uv`.

You should create your own Python environment inside the container. Store it in your home directory or another directory that is mounted into the container.

For example:

```text
$HOME/venvs/jupyter_ap
```

Because your home directory is persistent, the environment remains available after you log out or restart JupyterHub.

The recommended setup is:

```text
Container Python
        |
        +-- $HOME/venvs/jupyter_ap
                |
                +-- user-installed packages
                +-- ipykernel
                +-- Jupyter kernel registration
```

The user environment uses Python from the container:

```text
/usr/bin/python3.12
```

It does not use the older host Python installation.

---

## Create a virtual environment

Choose a location in your home directory:

```bash
mkdir -p "$HOME/venvs"
```

Create a new environment using Python from the container:

```bash
uv venv --python /usr/bin/python3.12 "$HOME/venvs/jupyter_ap"
```

The `--python /usr/bin/python3.12` option is important. It explicitly selects the Python supplied by the container.

---

## Activate the environment

```bash
source "$HOME/venvs/jupyter_ap/bin/activate"
```

Check that the environment is active:

```bash
which python
python --version
python -c '
import sys
print("executable:", sys.executable)
print("prefix:", sys.prefix)
print("base prefix:", sys.base_prefix)
'
```

The output should be similar to:

```text
executable: /users/your-user/venvs/jupyter_ap/bin/python
prefix: /users/your-user/venvs/jupyter_ap
base prefix: /usr
```

The `base prefix` of `/usr` confirms that the environment was created from the container's Python installation.

---

## Install packages

Install the Jupyter kernel package and your project package:

```bash
uv pip install ipykernel apantias
```

For a specific beta release:

```bash
uv pip install ipykernel apantias==3.0b2
```

Install additional packages as required:

```bash
uv pip install numpy scipy pandas matplotlib
```

All packages are installed into:

```text
$HOME/venvs/jupyter_ap
```

They do not modify the container image.

---

## Register the environment as a Jupyter kernel

With the environment activated, run:

```bash
python -m ipykernel install \
    --user \
    --name singularity_ap \
    --display-name "Python (singularity_ap)"
```

The kernel will appear in JupyterLab as:

```text
Python (singularity_ap)
```

Check that the kernel was registered:

```bash
jupyter kernelspec list
```

Inspect the kernel specification:

```bash
cat "$HOME/.local/share/jupyter/kernels/singularity_ap/kernel.json"
```

The `argv` section should point to the Python executable in your persistent environment, for example:

```json
{
  "argv": [
    "/users/your-user/venvs/jupyter_ap/bin/python",
    "-m",
    "ipykernel_launcher",
    "-f",
    "{connection_file}"
  ],
  "display_name": "Python (singularity_ap)",
  "language": "python"
}
```

The environment does not need to be activated when you select the kernel in JupyterLab. The kernelspec already points directly to the correct Python executable.

---

## Complete initial setup

The complete setup is:

```bash
mkdir -p "$HOME/venvs"

uv venv \
    --python /usr/bin/python3.12 \
    "$HOME/venvs/jupyter_ap"

source "$HOME/venvs/jupyter_ap/bin/activate"

uv pip install ipykernel apantias

python -m ipykernel install \
    --user \
    --name singularity_ap \
    --display-name "Python (singularity_ap)"
```

After this, select the kernel named:

```text
Python (singularity_ap)
```

in JupyterLab.

---

## Add packages later

You do not need to recreate the environment.

Start a new container session and activate the existing environment:

```bash
source "$HOME/venvs/jupyter_ap/bin/activate"
```

Install additional packages:

```bash
uv pip install package-name
```

For example:

```bash
uv pip install matplotlib seaborn xarray
```

The packages remain installed in your home directory.

---

## Install a local package in editable mode

Activate the environment:

```bash
source "$HOME/venvs/jupyter_ap/bin/activate"
```

Install your local package:

```bash
uv pip install -e "$HOME/repo_path"
```

For example:

```bash
uv pip install -e "$HOME/projects/my-analysis"
```

Editable mode means that changes to the source directory are immediately visible to Python without reinstalling the package.

---

## Use a project-local environment

You can also place the environment directly inside a project directory.

```bash
mkdir -p "$HOME/projects/my-analysis"
cd "$HOME/projects/my-analysis"

uv venv \
    --python /usr/bin/python3.12 \
    .venv

source .venv/bin/activate

uv pip install ipykernel numpy pandas
```

Register it as a kernel:

```bash
python -m ipykernel install \
    --user \
    --name my-analysis \
    --display-name "Python (my-analysis)"
```

This creates:

```text
$HOME/projects/my-analysis/.venv
```

---

## Create an environment from a pyproject.toml

For a project managed with `uv`:

```bash
cd "$HOME/projects/my-analysis"

uv sync \
    --python /usr/bin/python3.12
```

This creates or updates:

```text
$HOME/projects/my-analysis/.venv
```

Register the environment as a kernel:

```bash
uv run python -m ipykernel install \
    --user \
    --name my-analysis \
    --display-name "Python (my-analysis)"
```

---

## Check the active Python

Use:

```bash
python -c '
import sys
print("executable:", sys.executable)
print("prefix:", sys.prefix)
print("base prefix:", sys.base_prefix)
print("version:", sys.version)
'
```

The executable should point into your user environment:

```text
.../venvs/jupyter_ap/bin/python
```

The base prefix should be:

```text
/usr
```

---

## Check uv

```bash
uv --version
```

Check the uv Python preference:

```bash
env | grep '^UV_'
```

The container is configured to use:

```text
UV_PYTHON_PREFERENCE=only-system
```

This means `uv` should use Python installed in the container rather than installing a separate Python version into your home directory.

---

## Download a newer image

After a Jenkins build, download an image with:

```bash
singularity pull \
    "$HOME/jupyter-danae-main.sif" \
    https://singularity.vbc.ac.at/v1/imagefile/demo/jupyter-danae:main
```

Current image:

```text
/eos/vbc/group/darkmatter/experiments/danae/jupyter_images/jupyter-danae:1.0b2
```

---

## Important notes

### Create environments inside the container

Create the environment from an Apptainer/Singularity terminal or from a JupyterHub terminal running inside the container.

Do not create it on the login node and then use it inside the container. A login-node environment may contain packages compiled against the host operating system and host glibc.

### Store environments on persistent storage

Good locations include:

```text
$HOME/venvs/my-environment
$HOME/projects/my-project/.venv
```

Do not store the only copy of an environment in `/tmp`.

### Do not use the server environment as your personal environment

The container's JupyterHub server environment is:

```text
/opt/jupyter/.venv
```

Do not install personal packages there. It is part of the immutable container image.

Create a separate environment under your home directory instead.

### Activating is only needed for package management

You need to activate the environment when installing packages manually:

```bash
source "$HOME/venvs/jupyter_ap/bin/activate"
uv pip install package-name
```

You do not need to activate it inside JupyterLab after registering the kernel. The kernelspec points directly to the correct Python executable.

### The environment is not automatically updated when the image changes

If the container's Python or operating system changes significantly, an existing environment may need to be recreated.

To remove and recreate an environment:

```bash
rm -rf "$HOME/venvs/jupyter_ap"

uv venv \
    --python /usr/bin/python3.12 \
    "$HOME/venvs/jupyter_ap"

source "$HOME/venvs/jupyter_ap/bin/activate"

uv pip install ipykernel apantias

python -m ipykernel install \
    --user \
    --name singularity_ap \
    --display-name "Python (singularity_ap)"
```

---

## Quick reference

```bash
# Create
uv venv --python /usr/bin/python3.12 "$HOME/venvs/jupyter_ap"

# Activate
source "$HOME/venvs/jupyter_ap/bin/activate"

# Install packages
uv pip install ipykernel apantias

# Register kernel
python -m ipykernel install \
    --user \
    --name singularity_ap \
    --display-name "Python (singularity_ap)"

# List kernels
jupyter kernelspec list

# Install an editable package
uv pip install -e "$HOME/repo_path"

# Check Python
python -c 'import sys; print(sys.executable); print(sys.prefix)'
```
