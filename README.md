# Employee Payroll Management System

A lightweight, console-based **Employee Payroll Management System** written in Java. This project demonstrates core Object-Oriented Programming (OOP) concepts—including abstraction, inheritance, encapsulation, and polymorphism—to manage employee records, validate inputs, and automate salary calculations.

## 🚀 Features

* **Multi-Type Employee Support:** Manage **Full-Time**, **Part-Time**, and **Contract** employees with distinct salary calculation rules.
* **Input Validation & Duplicate Checks:** Prevents duplicate employee IDs, negative salaries, and deductions exceeding gross pay.
* **Employee Directory & Search:** View all registered employees or perform a case-insensitive lookup by Employee ID.
* **Automated Payslip Generation:** Prints formatted individual payslips detailing gross salary, deductions, and net pay.
* **Organization Payroll Summary:** Calculates total headcount, total gross payout, total deductions, and total net salary across all records.

## 🏗️ Architecture & OOP Design

* **`PayrollManagementSystem`**: The main entry point handling the interactive CLI menu and robust `Scanner` input validation.
* **`Employee` (Abstract Class)**: Defines common attributes (`id`, `name`, `department`, `deduction`) and enforces salary calculation contracts via abstract methods.
* **`FullTimeEmployee` / `PartTimeEmployee` / `ContractEmployee`**: Concrete subclasses overriding `calculateGrossSalary()` based on employment terms.
* **`PayrollManager`**: Manages in-memory storage using an `ArrayList<Employee>` and handles search and summary aggregations.

## 🛠️ Getting Started

### Prerequisites
* Java Development Kit (**JDK 8** or higher)

### Compilation & Execution
*(Note: Ensure your main file is named `PayrollManagementSystem.java` without spaces in the class name.)*

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd employee-payroll-system
   ```

2. **Compile the code:**
   ```bash
   javac PayrollManagementSystem.java
   ```

3. **Run the application:**
   ```bash
   java PayrollManagementSystem
   ```
