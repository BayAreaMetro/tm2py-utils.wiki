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
- **7-Zip** command-line executable (`7z.exe`) placed in:
  ```
  C:\GitHub\tm2py-utils\tm2py_utils\bin\7z.exe
  ```
  > If missing, download from https://www.7-zip.org/ and copy `7z.exe` into that folder.

## 📁 Script Location

Ensure the script is located at:
```
C:\GitHub\tm2py-utils\tm2py_utils\scripts\archive.py
```

## ✅ Usage in Visual Studio

1. **Open Your Project**  
   - Launch Visual Studio  
   - Open or create a Python project  

2. **Add the Script**  
   - In **Solution Explorer**, right-click your project → **Add → Existing Item…**  
   - Select `archive.py`  

3. **Set as Startup File**  
   - Right-click `archive.py` in Solution Explorer → **Set as Startup File**  

4. **Configure Debug Arguments**  
   - Right-click the project → **Properties**  
   - Select the **Debug** tab  
   - Under **Script Arguments**, enter:
     ```
     "D:\model_runs\run_2025_05" "D:\archives"
     ```
     > Use quotes if paths contain spaces.

5. **Run**  
   - Press **F5** or click **Start**  
   - The script will:
     - Gather files from specified subfolders  
     - Create a timestamped `.7z` archive in your archive directory  
     - Write `ARCHIVED.txt` in the model run directory  

## 📤 Example Output

- **Model Run Directory:** `D:\model_runs\run_2025_05`  
- **Archive Directory:**   `D:\archives`

Result:
```
D:\archives\2025-05-29_14-30-00.7z
D:\model_runs\run_2025_05\ARCHIVED.txt
```

## 🔧 Command-Line Alternative

Activate your environment and run directly:
```bash
conda activate tm2py-utils
python C:\GitHub\tm2py-utils\tm2py_utils\scripts\archive.py \
  "D:\model_runs\run_2025_05" "D:\archives"
```

## 🧠 Notes

- Skips subfolders like `emme_project/*/emmemat`  
- Processes files in chunks of 100 (modifiable via the `CHUNK_SIZE` parameter)  
- Uses `7z.exe` for performance over pure-Python compression  



