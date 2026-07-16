<!-- markdownlint-disable MD033 -->
<div align="center">

# Data Science Research with Python

A hands-on learning repository for **Jupyter Notebooks**, **Python basics**, and **NumPy** fundamentals.

[![Python](https://img.shields.io/badge/Python-3.14%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![NumPy](https://img.shields.io/badge/NumPy-1.x-013243?logo=numpy&logoColor=white)](https://numpy.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

</div>

![Project banner](assets/banner.svg)

---

## Table of Contents

- [Data Science Research with Python](#data-science-research-with-python)
  - [Table of Contents](#table-of-contents)
  - [About](#about)
  - [Features](#features)
  - [Project Structure](#project-structure)
  - [Getting Started](#getting-started)
    - [Prerequisites](#prerequisites)
    - [Installation](#installation)
    - [Run Jupyter](#run-jupyter)
  - [Topics Covered](#topics-covered)
  - [Screenshots](#screenshots)
  - [Technologies](#technologies)
  - [Acknowledgments](#acknowledgments)

---

## About

This is a personal educational project created while learning data science and scientific computing with Python. It contains a collection of Jupyter notebooks that explore Python syntax, built-in modules, package management inside notebooks, and the basics of NumPy arrays.

The goal is to keep everything organized in one place and provide a clear starting point for anyone who wants to follow the same learning path.

---

## Features

- Step-by-step Jupyter notebooks for beginners
- Examples of Python variables, built-in modules, and package installation
- NumPy one-dimensional array exercises
- Clear folder structure separating Jupyter basics from NumPy practice
- Ready-to-use virtual environment setup instructions

---

## Project Structure

```text
.
├── .gitignore
├── 1. Jupyter/
│   ├── First Notebook.ipynb          # Notebook cells, variables, markdown sections
│   ├── Second Notebook.ipynb         # Working with the os module and environment
│   ├── Third Notebook.ipynb          # Installing packages and HTTP requests
│   ├── start.txt                     # Jupyter setup commands
│   └── untitled.md                   # Draft markdown file
├── assets/
│   ├── banner.svg                    # Main project banner
│   └── banner-numpy.svg              # NumPy section banner
├── 2. NumPy/
│   └── NumPy One Dimension.ipynb     # 1D NumPy arrays: shape, dtype, indexing
└── README.md
```

---

## Getting Started

### Prerequisites

- [Python](https://www.python.org/downloads/) 3.14 or higher
- A terminal with PowerShell or Command Prompt (Windows)

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Solod-S/data-science-research-python.git
   cd data-science-research-python
   ```

2. Create and activate a virtual environment:

   ```powershell
   py -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

3. Upgrade pip and install Jupyter:

   ```powershell
   python -m pip install --upgrade pip
   python -m pip install notebook
   ```

For the global JupyterLab installation, see the [Jupyter installation guide](https://jupyter.org/install).

### Run Jupyter

Start the classic Jupyter Notebook server:

```powershell
python -m jupyter notebook
```

Or run JupyterLab globally:

```powershell
python -m jupyterlab
```

---

## Topics Covered

| Notebook                    | Topic                                                                                              |
| --------------------------- | -------------------------------------------------------------------------------------------------- |
| `First Notebook.ipynb`      | Jupyter interface, code cells, variables, markdown headings                                        |
| `Second Notebook.ipynb`     | Python `os` module, environment variables, built-in functions                                      |
| `Third Notebook.ipynb`      | Installing packages in notebooks, importing `openai`/`flask`, HTTP requests with `requests`        |
| `NumPy One Dimension.ipynb` | Creating 1D arrays, sorting, indexing, `shape`, `ndim`, `size`, `dtype`, `itemsize`, type coercion |

---

## Screenshots

<div align="center">
  <img src="assets/banner.svg" alt="Project banner" width="100%">
</div>

---

## Technologies

- [Python](https://www.python.org/)
- [Jupyter Notebook](https://jupyter.org/)
- [NumPy](https://numpy.org/)
- [Requests](https://requests.readthedocs.io/)
- [Flask](https://flask.palletsprojects.com/) (installed in notebook)
- [OpenAI Python SDK](https://github.com/openai/openai-python) (installed in notebook)

---

## Acknowledgments

- [Project Jupyter](https://jupyter.org/) for the interactive notebook environment
- [NumPy](https://numpy.org/) for the foundation of scientific computing in Python
- This repository was built as part of a self-paced data science learning journey

---

<div align="center">
  Made for learning and experimenting with Python data science.
</div>
