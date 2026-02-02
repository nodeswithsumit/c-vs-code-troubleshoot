# GCC vs. G++: What's the Difference?

A common question for beginners is whether `gcc` and `g++` are the same. While they both come from the same family (GNU Compiler Collection), they have distinct roles.

## Short Answer
- **`gcc`** is primarily for **C** programs.
- **`g++`** is primarily for **C++** programs.

## Key Differences

| Feature | `gcc` | `g++` |
| :--- | :--- | :--- |
| **Primary Language** | C | C++ |
| **Default Context** | Treats `.c` as C and `.cpp` as C++. | Treats both `.c` and `.cpp` as C++. |
| **Standard Library** | Does NOT link C++ libraries by default. | Automatically links the C++ Standard Library. |
| **Macro Definitions** | Defines `__ASSEMBLER__`, etc. | Defines `__cplusplus`. |

## Which one should I use?
- If you are writing **C** (`.c` files), use `gcc`.
- If you are writing **C++** (`.cpp` files), use `g++`.

> [!TIP]
> While you *can* compile C++ with `gcc`, you would have to manually link the libraries (e.g., `gcc main.cpp -lstdc++`). Using `g++` is much easier because it does this for you automatically.

---

## Examples

### 1. Compiling a C Program (`.c`)
Use `gcc` for your C files:
```bash
# Command
gcc hello.c -o hello_c

# Run it
./hello_c
```

### 2. Compiling a C++ Program (`.cpp`)
Use `g++` for your C++ files:
```bash
# Command
g++ main.cpp -o hello_cpp

# Run it
./hello_cpp
```

### 3. PowerShell Diagnostic (Windows)
You can test if both are installed and working in PowerShell:
```powershell
# Test GCC (C)
gcc --version

# Test G++ (C++)
g++ --version
```

---
[Back to README](../README.md)
