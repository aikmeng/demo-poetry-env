# Python Environment Setup Demo

This repository demonstrates how Python code behavior can differ between Python versions. Specifically, it shows a script that runs successfully on Python 3.12 but fails on Python 3.13 due to the removal of the `telnetlib` module from the standard library in Python 3.13.

We will use `pyenv` to manage Python versions, `pipx` to install Python applications in isolated environments, and `poetry` for dependency management.

## Prerequisites

*   A Unix-like operating system (macOS, Linux, WSL)
*   `git`
*   `curl` or `brew` (for macOS)

## Setup Instructions

### 1. Install `pyenv`

`pyenv` lets you easily switch between multiple versions of Python.

```bash
# Using the pyenv-installer is a common method
curl https://pyenv.run | bash
```

> **Note:** Make sure to add the `pyenv` initialization script to your shell's startup file (`.bashrc`, `.zshrc`, etc.) as instructed by the installer output. This is a crucial step.

### 2. Install Python Versions

Use `pyenv` to install a version of Python 3.12 and a version of Python 3.13.

```bash
# Install a Python 3.12.x version (e.g., 3.12.11)
pyenv install 3.12.11

# Install a Python 3.13.x version (e.g., 3.13.0)
pyenv install 3.13.7

# Verify installations
pyenv versions
```

### 3. Install `pipx`

`pipx` is used to install and run Python applications in isolated environments. It's the recommended way to install command-line tools like `poetry`.

```bash
pip install --user pipx
pipx ensurepath
```

### 4. Install `poetry`

`poetry` is a modern tool for dependency management and packaging in Python.

```bash
pipx install poetry
```

## Running the Demo

### 1. Test with Python 3.12 (Success Case)

First, let's set our local environment to use Python 3.12.

```bash
# Set the Python version for this directory
pyenv local 3.12.11

# Check python version to be 3.12.11
python --version

# poetry to use 3.12.11
poetry env use python

# Install project dependencies using poetry
poetry install

# Run the script based on script configuration in pyproject.toml
poetry run demo
```

**Expected Output:**
```
Imported telnetlib
```
This works because `telnetlib` is part of the standard library in Python 3.12.

### 2. Test with Python 3.13 (Failure Case)

Now, switch the environment to Python 3.13.

```bash
# Set the Python version for this directory
pyenv local 3.13.7

# Check python version to be 3.13.7
python --version

# poetry to use 3.13.7
poetry env use python

# Poetry will detect the version change and create a new virtual environment.
poetry install

# Run the script based on script configuration in pyproject.toml
poetry run demo
```

**Expected Output:**

You will see a `ModuleNotFoundError` because `telnetlib` has been removed.

```
ModuleNotFoundError: No module named 'telnetlib'
```

## Conclusion

This simple example highlights the importance of specifying and managing the Python version for a project. Tools like `pyenv` and `poetry` are essential for creating reproducible and stable development environments, preventing issues caused by breaking changes between major language versions.
