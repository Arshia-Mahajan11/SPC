# SPC Practicals — 26CSE0105

This repository contains the 30 practical programs from the **Structured Programming Concepts** lab plan (C programming). Each practical covers 2 lectures of the 60-lecture lab plan.

## Practical list
1. Installing GCC, Setting up IDE and the First “Hello, World!” Program
2. Printing “Hello, C!” with Comments, main() and Basic Syntax
3. Macros and Preprocessor Directives
4. Taking User Input and Printing Student Details in a Formatted Way
5. Variables of Different Types, Constants, Naming Conventions and Scope
6. Data Types, Type Modifiers, sizeof() and Arithmetic Operations
7. Arithmetic, Relational, Logical, Assignment, Increment/Decrement and Bitwise Operators
8. Ternary Operator (Maximum of Three Numbers) and Type Casting
9. Evaluating Mathematical Equations
10. Grade Calculation using if-else Ladder and switch-case
11. Sum of First n Natural Numbers using while Loop
12. Armstrong Number using for Loop
13. Counting Digits and Reversing a Number
14. Generating the Fibonacci Series
15. Switch-Case Programs: Vowel/Consonant and Positive/Negative/Zero
16. Printing Star Patterns using Nested Loops
17. Number Pattern (Multiplication Table Grid)
18. First 10 Fibonacci Numbers, Sum of Even Numbers and break / continue / goto
19. Displaying Prime Numbers Between Intervals using a Function
20. User-Defined Functions: Factorial, Prime Check and Swap
21. Storage Classes: auto, static, register and extern
22. Arrays: Marks Analysis and 2D Array Matrix Addition
23. Finding Duplicate Elements in an Array
24. Multiplying Two Matrices using Multi-Dimensional Arrays
25. Transpose of a Matrix
26. Structure for Student Details (Array of Structures)
27. Adding Two Distances (Inch and Feet) using Structures
28. Adding Two Complex Numbers using Structures
29. Storing Employee Information: Array of Structures and Array within a Structure
30. Menu-Driven Program for In-built String Functions

## How to run
- Open the relevant practical folder (`Practical-NN-...`) and read its `README.md` (objective, concepts, sample output).
- Compile C programs with GCC:
  ```bash
  gcc -Wall program.c -o program
  ./program
  ```
- Practical 9 uses `math.h`, so compile it with `-lm`:
  ```bash
  gcc -Wall equations.c -o equations -lm
  ```

## Requirements
- GCC compiler: `sudo apt install build-essential` (Ubuntu/Debian), MinGW or Code::Blocks on Windows
- Programs that take input read from the keyboard (`scanf`), so type the values when prompted.

## Notes
- Practical 16 includes a bonus pyramid pattern; pattern (b) is the right-aligned triangle.
- `strrev()` is not available in GCC, so Practical 30 uses a hand-written `reverse_string()` function.
