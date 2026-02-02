# C/C++ Development with VS Code (Cross-Platform)

This repository provides a pre-configured environment for development in C and C++ using Visual Studio Code on **Windows, macOS, and Linux**.

## Getting Started

### 1. Prerequisites
You need a C/C++ compiler installed on your system:

- **Windows**: Follow our [First-Time MinGW Setup Guide](docs/windows_mingw_setup.md) for detailed installation.
- **macOS**: Install Xcode Command Line Tools.
  ```bash
  xcode-select --install
  ```
- **Linux (Ubuntu/Debian)**:
  ```bash
  sudo apt update && sudo apt install build-essential gdb
  ```

### 2. VS Code Extensions
Install the following extensions:
- [C/C++ Extension Pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools-extension-pack) (Microsoft)

### 3. Usage
1. Open this folder in VS Code.
2. Open `hello.c` or `main.cpp`.
3. **Build**: Press `Cmd+Shift+B` (Mac) or `Ctrl+Shift+B` (Win/Linux).
4. **Debug**: Press `F5` or go to the "Run and Debug" tab.

---

## Detailed Troubleshooting Guides

To provide better solutions, I've created detailed guides for different types of errors:

- [Build & Compiler Errors](docs/build_errors.md) - For issues like "g++ not recognized".
- [IntelliSense & Header Errors](docs/intellisense_errors.md) - For fixing red squiggles and missing includes.
- [Debugging Errors](docs/debugging_errors.md) - For issues when F5 doesn't work.
- [GCC vs. G++ Guide](docs/gcc_vs_gpp.md) - Understanding the difference and usage examples.
- [C Common Errors & Multi-file guide](docs/c_common_errors.md) - Examples of coding errors and how to handle multiple files.

---

## Repository Structure
- `.vscode/`: Configuration files for build and debug.
- `docs/`: Detailed troubleshooting guides.
- `hello.c`: Sample C program.
- `main.cpp`: Sample C++ program.
