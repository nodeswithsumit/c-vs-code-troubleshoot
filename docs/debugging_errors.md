# Debugging Errors & Solutions

This guide helps resolve issues when the debugger fails to start.

## 1. Debugger fails to start (preLaunchTask failed)

**Symptoms:**
- An error popup says `The preLaunchTask 'C/C++: g++ build active file' terminated with exit code 1`.

**Solution:**
- This usually means your code has a syntax error. Check the **Problems** tab in VS Code and fix any errors before attempting to debug.

## 2. "lldb-mi" or "gdb" not found

**Symptoms:**
- Debugging starts but immediately crashes with a "not found" error.

**Solutions:**
- **Mac**: `lldb` is included with Xcode Command Line Tools. Ensure they are installed.
- **Linux**: Install gdb using `sudo apt install gdb`.
- **Windows**: If using MinGW, ensure `gdb.exe` is in your `bin` folder and in your PATH.

---
[Back to README](../README.md)
