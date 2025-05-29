# 🗂️ Archive Utility for TM2 Model Runs

This script (`archive.py`) compresses selected output folders from a model run directory and archives them into a `.7z` file.

## 📋 Prerequisites

- **Anaconda** installed  
- A Conda environment with the required packages:
  ```bash
  conda create -n tm2py-utils python=3.10 py7zr tqdm
  conda activate tm2py-utils
  ```
- **7-Zip CLI** (`7z.exe` or `7z`) placed in the repository’s `bin/` folder.

## 📁 Repository Structure (relative paths)

Assuming you cloned your repo into `C:\GitHub\tm2py-utils` (or `~/GitHub/tm2py-utils`):

```
tm2py-utils/
├── bin/
│   └── 7z.exe
├── tm2py_utils/
│   └── scripts/
│       └── archive.py
└── README.md
```

- **7z executable**: `bin/7z.exe`  
- **Archive script**: `tm2py_utils/scripts/archive.py`


## 🔧 Run the script

From a terminal in the **repo root** (`C:\GitHub\tm2py-utils`):

```bash
1. start python

python

2. read in the necessary function

from tm2py_utils.scripts.archive import parse_cli_archive

3. run the archive function
 
parse_cli_archive(r'C:\path\to\model\run\directory', r'C:\path\to\archive\run\directory')"
```

## 🧠 Notes

- Default excludes: `emme_project/*/emmemat`  
- Chunks files in groups of 100 (change `CHUNK_SIZE` in code)  
- Uses the 7z CLI for speed over the Python `py7zr` library  



