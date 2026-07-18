# 🧑‍💼 Python OOP Employee Management System

## 📌 Project Overview

The **Employee Management System** is a console-based Python application developed using **Object-Oriented Programming (OOP)** concepts. It allows users to create and manage records of **Persons**, **Employees**, and **Managers** through a simple menu-driven interface.

This project demonstrates the use of:

- Classes and Objects
- Inheritance
- Encapsulation
- Constructors
- Method Overriding (concept)
- Lists for data storage
- Menu-driven programming

---

## 🚀 Features

- ➕ Create a Person
- 👨‍💼 Create an Employee
- 👨‍💻 Create a Manager
- 📋 Display stored records
- 🔐 Employee ID and Salary are encapsulated using private variables
- ❌ Exit the application safely

---

## 📂 Project Structure

```
Employee-Management-System/
│
├── employee_management.py
├── README.md
```

---

## 🏗️ Class Diagram

```
                Person
                   │
          ----------------
          │              │
      Employee
          │
      Manager
```

### 1. Person Class

**Attributes**
- Name
- Age

**Methods**
- `display_1()` → Displays person details.

---

### 2. Employee Class

**Inherits:** Person

**Additional Attributes**
- Employee ID (Private)
- Salary (Private)

**Methods**
- `get_id()`
- `get_salary()`
- `display_2()`

---

### 3. Manager Class

**Inherits:** Employee

**Additional Attribute**
- Department

**Methods**
- `display_3()`

---

## 💻 Technologies Used

- Python 3.x
- Object-Oriented Programming (OOP)

---

## ▶️ How to Run

### Step 1

Clone the repository

```bash
git clone https://github.com/yourusername/Employee-Management-System.git
```

### Step 2

Go to the project directory

```bash
cd Employee-Management-System
```

### Step 3

Run the program

```bash
python employee_management.py
```

---

## 📖 Program Menu

```
--- Python OOP Project: Employee Management System ---

1. Create a Person
2. Create an Employee
3. Create a Manager
4. Show Details
5. Exit
```

---

## 📝 Sample Output

```
1. Create a Person
Enter your name:
Rahul

Enter your Age:
22

Person Rahul added successfully.
```

### Employee Example

```
Enter your name:
Amit

Enter your Age:
28

Enter Employee ID:
EMP101

Enter Salary:
50000

Employee Amit added successfully.
```

### Manager Example

```
Enter your name:
Rohit

Enter your Age:
35

Enter Employee ID:
MGR201

Enter Salary:
90000

Enter Department:
IT

Manager Rohit added successfully.
```

---

## 📊 OOP Concepts Used

| Concept | Description |
|----------|-------------|
| Class | Person, Employee, Manager |
| Object | Instances of each class |
| Inheritance | Employee inherits Person, Manager inherits Employee |
| Encapsulation | Employee ID and Salary are private variables |
| Constructor | `__init__()` method |
| Methods | Display and Getter methods |

---

## 📈 Future Improvements

- Store records in a database
- Save records to a file
- Delete employee records
- Update employee details
- Search employee by ID
- Salary calculation
- Exception handling for invalid input
- Login authentication
- GUI using Tkinter or PyQt
- Database integration using MySQL or SQLite

---

## 🎯 Learning Outcomes

After completing this project, you will understand:

- Python Classes and Objects
- Inheritance
- Encapsulation
- Constructors
- Getter Methods
- Menu-driven Applications
- Managing Objects using Lists

---

## 👨‍💻 Author

**Chandan Nigam**

Python OOP Project – Employee Management System

---

## 📄 License

This project is created for educational purposes and is free to use and modify.
