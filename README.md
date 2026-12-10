# NTI_Embedded-SU26_Ass3

Assignment 3 from the NTI Embedded Systems summer course: 37 short C programs, `p1.c` to `p37.c`, each with its own `main()`.

These are host-compiled console programs, not microcontroller code. They cover the topics the assignment walked through:

- pointers, passing addresses to a function, and swapping through them
- bit operations and hex printing
- arrays: filling, printing, searching, and passing them to functions
- iteration versus recursion for the same problem
- strings: input, length, copying and reversing
- small arithmetic and formatting exercises, such as averages and multiplication tables

## Compiler and flags

gcc. The build task used when these were written (kept in `NTI_Embedded-SU26_Ass2/tasks.json`) is gcc 15.2.0 from MinGW-w64 on Windows with `-g`.

```bash
# Windows (MinGW-w64)
gcc -g p1.c -o p1.exe

# Linux or macOS
gcc -g p1.c -o p1 && ./p1
```

Add `-Wall` for warnings. Only the C standard library is used.

## A note on the .exe files

The repo used to contain a `.exe` next to every source file, 37 committed build outputs. They have been removed and `.gitignore` now ignores `*.exe`, `*.o`, `*.obj`, `*.out` and `a.out`. Build the one you want with the command above.
