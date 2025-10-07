# BigInt (BIG INTEGERS) in C++ with Example

In C++, the maximum number of digits supported by built-in types like `long long` is limited to around 20 digits. But what if you need to work with integers having hundreds or even thousands of digits?

This project implements a new data type called **BigInt**, allowing you to handle and compute with arbitrarily large integers directly in C++. It provides support for common arithmetic operations, conversions, and advanced number computations.

---

## 🚀 Features & Supported Operations

This BigInt library supports the following operations:

- ✅ Define and store big integers using strings
- ➕ Add two big integers
- ➖ Subtract two big integers
- ✖️ Multiply two big integers
- ➗ Divide two big integers
- 🧮 Modulo of two big integers
- ⬆️ Raise a big integer to a power
- 🟰 Compare two big integers (`==`, `<`, `>`, etc.)
- 📏 Count number of digits in a BigInt
- 🖨️ Print a BigInt cleanly
- 🔁 Convert an integer to a BigInt
- 🔢 Calculate the square root (floor value) of a BigInt

---

## 🧠 Applications of BigInt

This data type can be used for:

- Computing **Fibonacci numbers** for very large indices (up to 100,000+)
- Calculating **Catalan numbers** for large inputs
- Finding **Factorials** of numbers as large as 1000
- Performing arithmetic in cryptographic algorithms (RSA, modular math)
- Solving math-heavy problems in competitive programming or scientific simulations

---

## ⚙️ Implementation Approach

To design BigInt in C++, the following concepts are used:

- **String-based representation**: Numbers are stored in strings (in reverse order) to simplify digit-wise operations.
- **Digit-by-digit arithmetic**:
  - Addition/Subtraction handles carry/borrow manually
  - Multiplication follows schoolbook method (O(n²))
  - Division and modulo are implemented using subtraction and shifting
- **Operator Overloading**: Arithmetic and comparison operators are overloaded for intuitive usage.
- **Recursive Functions**: Used for power, factorial, Fibonacci, and Catalan number calculations.
- **Efficiency**: Optimized for large computations like `Fibonacci(10000)` or `Factorial(1000)`

---

## 🧪 Examples

**Addition:**
Input:
A = 123456789123456789123456789
B = 987654321987654321

A + B = 123457776777778776777778110

**Factorial:**
Input:
Factorial(50)

Output:
30414093201713378043612608166064768844377641568960512000000000000

