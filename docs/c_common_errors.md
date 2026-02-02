# Common C Programming Errors

This guide helps you identify and fix common mistakes when writing C code in VS Code.

## 1. Syntax & Compilation Errors

### A. Missing Semicolon
**Error:** `error: expected ';' before '...'`
```c
// WRONG
int main() {
    printf("Hello") // Missing semicolon
    return 0;
}

// CORRECT
int main() {
    printf("Hello");
    return 0;
}
```

### B. Format Specifier Mismatch
**Error:** Warnings like `format '%d' expects argument of type 'int', but argument 2 has type 'double'`
```c
// WRONG
float pi = 3.14;
printf("Value: %d", pi); // %d is for integers

// CORRECT
printf("Value: %f", pi); // %f is for floats
```

### C. Missing '&' in Scanf
**Symptom:** The program crashes (Segmentation Fault) or doesn't read the value.
```c
// WRONG
int age;
scanf("%d", age); // Missing &

// CORRECT
scanf("%d", &age);
```

## 2. Multi-File Project Errors

If you have two files, `main.c` and `utils.c`, and they call each other, your default "Build Active File" task will fail with:
`undefined reference to 'function_name'`

### How to Fix:
1. **Command Line:** Compile both files together:
   ```bash
   gcc main.c utils.c -o my_program
   ```
2. **VS Code Tasks:** Change `${file}` to `*.c` in your `.vscode/tasks.json` to compile all C files in the directory:
   ```json
   "args": [
       "-g",
       "${fileDirname}/*.c",
       "-o",
       "${fileDirname}/output_program"
   ]
   ```

## 3. Runtime Errors (Bugs)

### A. Uninitialized Variables
**Symptom:** You get a random, huge number instead of 0.
```c
// WRONG
int count; // Not initialized
printf("%d", count); // May print 18429402

// CORRECT
int count = 0;
```

---
[Back to README](../README.md)
