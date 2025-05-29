# 🗂️ Archive Utility for TM2 Model Runs

This script (`archive.py`) compresses selected output folders from a model run directory and archives them into a `.7z` file.

## 📋 Prerequisites

- **Anaconda** installed  
- **Visual Studio** (not VS Code) configured for Python development  
- A Conda environment with the necessary packages:
  ```bash
  conda create -n tm2py-utils python=3.10 py7zr tqdm
  conda activate tm2py-utils
