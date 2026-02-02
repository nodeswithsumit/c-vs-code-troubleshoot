# IntelliSense & Header Errors

This guide explains how to fix red squiggles and missing include errors in VS Code.

## 1. Missing Include ("#include <stdio.h> not found")

**Symptoms:**
- Red squiggles under `#include` statements.
- IntelliSense displays: `cannot open source file "stdio.h"`.

**Solutions:**

### Step 1: Check your Compiler Path
1. Press `Ctrl+Shift+P` (Win/Linux) or `Cmd+Shift+P` (Mac).
2. Type `C/C++: Edit Configurations (UI)`.
3. Scroll down to **Compiler path**.
4. Ensure it points to your actual compiler (e.g., `/usr/bin/g++` on Mac/Linux or the path to `g++.exe` on Windows).

### Step 2: Select the Correct Configuration
1. Click on the status bar in the bottom right where it says something like "Win32" or "Mac".
2. Select the configuration that matches your operating system.

## 2. Wrong C++ Standard

**Symptoms:**
- Modern C++ features (like `std::format` or `auto`) show as errors.

**Solution:**
1. Open `.vscode/c_cpp_properties.json`.
2. Update `"cppStandard"` to `"c++17"` or `"c++20"`.

---
[Back to README](../README.md)
