# Jupyter Setup Guide

Quick reference for installing and running Jupyter in this project.

## Official Installation Guide

<https://jupyter.org/install>

## Local Setup (Recommended)

Create and activate a virtual environment:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Upgrade pip and install Jupyter Notebook:

```powershell
python -m pip install --upgrade pip
python -m pip install notebook
```

Run the classic Jupyter Notebook server:

```powershell
python -m jupyter notebook
```

## Global Setup

Run JupyterLab globally:

```powershell
python -m jupyterlab
```

---

_Keep this file next to the notebooks so you can quickly spin up the environment again._
