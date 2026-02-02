# Build Errors & Solutions

This guide covers common issues encountered while building C/C++ projects in VS Code.

## 1. Compiler Not Found ("g++ is not recognized")

**Symptoms:**
- Error message in terminal: `'g++' is not recognized as an internal or external command`.
- Build task fails with `The term 'g++' is not recognized`.

### Windows: Detailed Path Setup & Diagnostics

If you've installed MinGW (MSYS2) but VS Code still can't find it, follow these steps.

#### A. Diagnostic: Test in PowerShell
Run these commands in **PowerShell (as Admin)** to check your current status:

```powershell
# 1. Check if g++ is in the path
Get-Command g++ -ErrorAction SilentlyContinue

# 2. Check the version if it exists
g++ --version
```

**Expected Error Output:**
If you see something like `Get-Command : The term 'g++' is not recognized...`, your path is NOT set correctly.

#### B. Solution: Set Path via PowerShell (Admin)
If you know where your MinGW `bin` folder is (e.g., `C:\msys64\mingw64\bin`), you can add it to the System Path permanently with this command:

```powershell
# Replace the path below with your actual MinGW bin folder path
$newPath = "C:\msys64\mingw64\bin"
[Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path", "Machine") + ";$newPath", "Machine")
```
> [!IMPORTANT]
> You **MUST restart VS Code** after running this command for the changes to take effect.

#### C. Manual Solution (GUI)
1. Press the `Windows Key` and search for **"Edit the system environment variables"**.
2. Click **Environment Variables** (bottom right).
3. Under **System variables**, find **Path** and click **Edit**.
4. Click **New** and paste the path to your MinGW bin folder (e.g., `C:\msys64\mingw64\bin`).
5. Click **OK** on all windows and **Restart VS Code**.

### macOS: Quick Fix
1. Open terminal.
2. Run `xcode-select --install`.
3. Follow the prompts to install the Apple Command Line Tools.

### Linux: Quick Fix
1. Open terminal.
2. Run `sudo apt update && sudo apt install build-essential`.

## 2. Linking Errors ("undefined reference to...")

**Symptoms:**
- The build starts but fails with `undefined reference to 'main'` or similar.

**Solution:**
- Ensure you have saved your file (`Ctrl+S` or `Cmd+S`) before building.
- Make sure you are building the file that contains the `main()` function.

---
[Back to README](../README.md)
