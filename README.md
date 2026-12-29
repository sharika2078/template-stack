Stack Application Using Templates

A menu-driven C++ application that implements a Stack data structure using Class Templates. The program demonstrates generic programming by allowing a single stack implementation to handle multiple data types.

Features

- Supports "int", "char", "float", "double", and "string" data types.
- Implements Push, Pop, and Display operations.
- Uses a fixed stack capacity of 5 elements.
- Handles Stack Overflow and Stack Underflow conditions.
- Provides an option to continue with an existing stack or create a new stack.
- Handles invalid menu choices.
- Uses templates to achieve code reusability and flexibility.

Concepts Used

- C++ Class Templates
- C++ Function Templates
- Stack Data Structure (LIFO)
- Arrays
- Object-Oriented Programming
- Generic Programming
- Conditional Statements and Loops

Compilation and Execution

Compile using GCC:

g++ -std=c++11 main.cpp -o stack

Run:

./stack

For Windows:

stack.exe

Data Structures

Stack (Last In, First Out – LIFO)

The stack follows the LIFO principle, where the last element inserted is the first element removed.

Operations

Operation| Description
Push| Inserts an element into the stack.
Pop| Removes the top element from the stack.
Display| Displays all elements currently present in the stack.
