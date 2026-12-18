# Lesson 6 — Functions & Scope

**Lesson Overview**

Copy-pasting code to reuse it works, until it doesn't. The moment you need to change the logic, you have to change it everywhere it appears, and one missed spot is a bug. This week you'll learn the better approach: functions. You'll define them, pass data in and out, understand where variables live, and then put that knowledge into practice by refactoring an earlier script. You can see firsthand what cleaner, more modular code actually looks like.

**Learning Objectives**

This week, I can...

* Define a function with parameters, default values, and a return value.
* Explain the difference between local and global scope and identify scope-related bugs.
* Write `assert` statements that test my own functions, and recognize a function that prints a value instead of returning it.
* Refactor a script into named functions and explain why the result is easier to read and reuse.

## Topics

1. **[Defining Functions: Parameters and Return Values](https://github.com/Code-the-Dream-School/python-intro-v1/blob/main/lessons/06%20-%20Functions%20and%20Scope/01_defining_functions.md)**

   `def` syntax; positional parameters; default parameter values; `return`; calling functions and using return values; checking a function with `assert`

3. **[Variable Scope](https://github.com/Code-the-Dream-School/python-intro-v1/blob/main/lessons/06%20-%20Functions%20and%20Scope/02_variable_scope.md)**
   
   Local vs. global variables; why local scope matters; what happens when a function name shadows a global; common scope bugs

5. **[Refactoring Earlier Scripts Into Functions](https://github.com/Code-the-Dream-School/python-intro-v1/blob/main/lessons/06%20-%20Functions%20and%20Scope/03_refactoring_with_functions.md)**
   
   Taking a script from a previous week and breaking it into named functions; identifying what should be a function vs. top-level code;
   docstrings (brief intro); why modularity makes code easier to test and reuse
