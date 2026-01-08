# 🔢 Bitwise Utility Tool (C)

![C](https://img.shields.io/badge/Language-C-blue.svg)
![CLI](https://img.shields.io/badge/Interface-CLI-green.svg)
![Beginner Friendly](https://img.shields.io/badge/Level-Beginner-orange.svg)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)

A simple **command-line Bitwise Utility Tool** written in **C** that allows users to perform common bitwise operations on two integers using an interactive menu-driven approach.

---

## 📌 Project Aim

To design and implement a utility program in C that performs fundamental **bitwise operations** such as:

- AND (`&`)
- OR (`|`)
- XOR (`^`)
- Left Shift (`<<`)
- Right Shift (`>>`)

---

## ✨ Features

- Menu-driven interface
- Supports five core bitwise operations
- Fast execution using low-level C operations
- Beginner-friendly and well-structured code
- Ideal for academic and lab assignments

---

## 🛠️ Tech Stack

| Component | Technology |
|---------|------------|
| Language | C |
| Compiler | GCC |
| Interface | Command Line (CLI) |
| OS Support | Windows / Linux / macOS |

---

## 📁 Project Structure

```

Bitwise-Utility-Tool/
│
├── bitwise_tool.c
├── README.md
└── architecture.md

````

---

## ⚙️ How to Compile & Run

### 🔹 Step 1: Compile
```bash
gcc bitwise_tool.c -o bitwise_tool
````

### 🔹 Step 2: Execute

```bash
./bitwise_tool
```

---

## 🧠 Supported Bitwise Operations

| Operation   | Symbol | Description                    |                                   |
| ----------- | ------ | ------------------------------ | --------------------------------- |
| AND         | `&`    | Sets bit if both bits are 1    |                                   |
| OR          | `      | `                              | Sets bit if at least one bit is 1 |
| XOR         | `^`    | Sets bit if bits are different |                                   |
| Left Shift  | `<<`   | Shifts bits to the left        |                                   |
| Right Shift | `>>`   | Shifts bits to the right       |                                   |

---

## 🏗️ Architecture Diagram

### 🔸 System Flow (Mermaid)

```mermaid
flowchart TD
    A[User] --> B[Input Two Integers]
    B --> C[Select Bitwise Operation]
    C --> D[Bitwise Processing Unit]
    D --> E[Display Result]
```

---

## 📌 Sample Output

```
===== Bitwise Utility Tool =====
Enter first integer: 10
Enter second integer: 3

Choose Bitwise Operation:
1. AND
2. OR
3. XOR
4. Left Shift
5. Right Shift

Result: 2
```

---

## 🎯 Learning Outcomes

* Understanding of bitwise operators in C
* Hands-on experience with conditional logic
* Practice with menu-driven programs
* CLI-based user interaction

---

## 👨‍💻 Author

**Pankaj Kumar**
🎓 B.Tech Student
💻 C Programming | Problem Solving

---

## 📜 License

This project is developed for **educational purposes only**.

---

⭐ If you find this project useful, consider giving it a **star** on GitHub!

```


