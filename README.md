## 📌 Arbitrary Precision Calculator (APC)

This project implements an Arbitrary Precision Calculator using C and Doubly Linked Lists to perform arithmetic operations on large integers beyond the limits of standard data types.

### 🚀 Features
- Supports Addition (+), Subtraction (-), Multiplication (*), Division (/)
- Handles very large numbers (no overflow)
- Supports positive and negative integers
- Removes leading zeros for clean output
- Error handling for invalid inputs and division by zero

### 🛠️ Technologies Used
- C Programming
- Data Structures (Doubly Linked List)

### ⚙️ Working
Each digit of a number is stored in a node of a doubly linked list. Arithmetic operations are performed digit by digit similar to manual calculations.

### ▶️ Sample Execution
./a.out 123 + 456
Output: 579

./a.out -100 / 20
Output: -5



### 📂 Project Structure
- main.c → Input handling and operation selection
- apc.h → Declarations and macros
- apc.c → Utility functions
- add.c → Addition
- sub.c → Subtraction
- mul.c → Multiplication
- div.c → Division
