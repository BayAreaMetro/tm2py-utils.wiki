# 🗂️ Archive Utility for TM2 Model Runs

This script (`archive.py`) compresses selected output folders from a model run directory and archives them into a `.7z` file.

## 📋 Prerequisites

- **Anaconda** installed  
- **Visual Studio** (not VS Code) configured for Python development  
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

## ✅ Usage in Visual Studio

1. **Open the Project**  
   - Launch Visual Studio  
   - Open the `tm2py-utils` folder as a Python project  

2. **Add `archive.py`**  
   - In **Solution Explorer**, right-click your project → **Add → Existing Item…**  
   - Navigate to `tm2py_utils/scripts/archive.py` and add it  

3. **Set as Startup File**  
   - Right-click `archive.py` → **Set as Startup File**  

4. **Configure Debug Arguments**  
   - Right-click the project → **Properties** → **Debug** tab  
   - Under **Script Arguments**, enter:
     ```
     "<ABS_PATH_TO_MODEL_RUN>" "<ABS_PATH_TO_ARCHIVE_DIR>" --7z "../bin/7z.exe"
     ```
     - `<ABS_PATH_TO_MODEL_RUN>`: full path to the folder you want to archive  
     - `<ABS_PATH_TO_ARCHIVE_DIR>`: full path where archives will be saved  
     - `--7z "../bin/7z.exe"` points to the 7z executable relative to the script’s working dir  
     > Use quotes if paths contain spaces.

5. **Run**  
   - Press **F5** or click **Start**  
   - The script will:
     - Collect files from predefined subfolders  
     - Create a timestamped `.7z` in `<ARCHIVE_DIR>`  
     - Write `ARCHIVED.txt` in the `<MODEL_RUN>` folder  

## 📤 Example

```text
# From repo root C:\GitHub\tm2py-utils
Model Run Dir:     C:\Data\model_runs\run_2025_05
Archive Output Dir:C:\Data\archives
7z Exec (rel):     ..\bin\7z.exe
```

After running, you’ll see:

```
C:\Data\archives\2025-05-29_14-30-00.7z
C:\Data\model_runs\run_2025_05\ARCHIVED.txt
```

## 🔧 CLI Alternative

From a terminal in the **repo root** (`C:\GitHub\tm2py-utils`):

```bash
conda activate tm2py-utils
python tm2py_utils/scripts/archive.py \
  "C:/Data/model_runs/run_2025_05" "C:/Data/archives" \
  --7z "bin/7z.exe"
```

## 🧠 Notes

- Default excludes: `emme_project/*/emmemat`  
- Chunks files in groups of 100 (change `CHUNK_SIZE` in code)  
- Uses the 7z CLI for speed over the Python `py7zr` library  



