# Smart Banking System

A Java-based console application that simulates a banking system using **Object-Oriented Programming (OOP)** and **Multithreading**. The project demonstrates concurrent banking transactions with synchronized methods to ensure thread-safe operations and maintain data consistency.

---

## Features

- Create bank accounts
- Deposit money
- Withdraw money
- Balance inquiry
- Insufficient balance validation
- Thread-safe transactions using `synchronized`
- Multi-threaded transaction execution

---

## Technologies Used

- Java
- Object-Oriented Programming (OOP)
- Multithreading
- Synchronization

---

## Project Structure

```
JAVA PROJECTS
└── com
    └── smart_banking_system
        ├── Account.java
        ├── BankAccount.java
        ├── SavingAccount.java
        ├── CurrentAccount.java
        ├── TransactionThread.java
        └── Main.java
```

---

## OOP Concepts Implemented

- Classes & Objects
- Encapsulation
- Inheritance
- Abstraction
- Method Overriding
- Polymorphism
- Multithreading
- Synchronization

---

## Sample Output

```text
Thread-0 withdrew 50000.0
Available balance: 10000.0

Thread-1 deposited 10000.0
Total Balance: 20000.0

Thread-2 failed to withdraw 100000.0
Insufficient balance: 20000.0
```

---

## How to Run

### Step 1: Open Terminal

Navigate to the project root directory.

```bash
cd /d "e:\JAVA PROJECTS"
```

### Step 2: Compile the Project

```bash
javac com\smart_banking_system\*.java
```

### Step 3: Run the Project

```bash
java -cp . com.smart_banking_system.Main
```

---

## Project Highlights

- Simulates real-world banking transactions.
- Supports concurrent deposits and withdrawals using multiple threads.
- Prevents race conditions through synchronized methods.
- Demonstrates core Java concepts with a practical use case.
- Designed as a beginner-friendly project for Java and OOP learning.

---

## Future Enhancements

- Transaction History
- Interest Calculation
- Fund Transfer Between Accounts
- Login Authentication
- File/Database Storage
- Console Menu Interface

---

## Author

**Mahendra Pratap Singh**

- GitHub: https://github.com/code-mpratap
- LinkedIn: https://www.linkedin.com/in/mpratap1711