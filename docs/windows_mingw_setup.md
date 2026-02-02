# First-Time MinGW Setup for Windows

If you are a first-time user and need to set up C/C++ on Windows, this is the guide for you!

## Step 1: Download and Install MSYS2
1. Go to [msys2.org](https://www.msys2.org/) and download the installer.
2. Run the installer and follow the prompt (default settings are fine).
3. Once finished, a terminal will open. Type this command to install the MinGW-w64 toolchain:
   ```bash
   pacman -S --needed base-devel mingw-w64-ucrt-x86_64-toolchain
   ```
4. Press `Enter` to install all members of the group.

## Step 2: Add MinGW to your Path
Windows won't know where `gcc` or `g++` is until you tell it.

1. Find your `bin` folder. It is usually at: `C:\msys64\mingw64\bin`
2. Open **PowerShell** and run the command for your preferred scope:

   **Option A: For your Windows User only (Recommended)**  
   This adds the path only for your account. You usually don't need Admin for this.
   ```powershell
   $newPath = "C:\msys64\mingw64\bin"
   [Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path", "User") + ";$newPath", "User")
   ```

   **Option B: For the whole Machine (All Users)**  
   This adds the path for every user on the PC. You **must** run PowerShell as **Administrator**.
   ```powershell
   $newPath = "C:\msys64\mingw64\bin"
   [Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path", "Machine") + ";$newPath", "Machine")
   ```

3. **Restart your computer** or at least restart VS Code.

## Step 3: Verify Installation
Open a new PowerShell window and type:
```powershell
gcc --version
```
If you see a version number (e.g., `gcc (Rev2, Built by MSYS2 project) 13.2.0`), you are ready!

## Step 4: Open this project in VS Code
1. Open VS Code.
2. Go to `File` -> `Open Folder...` and select the `c-vs-code` folder.
3. Open `hello.c`.
4. Press `Cmd+Shift+B` (or `Ctrl+Shift+B`) to build!

---
## Still having issues?
Refer to the [Build & Compiler Errors](build_errors.md) guide for detailed troubleshooting and diagnostic commands.

---
[Back to README](../README.md)
