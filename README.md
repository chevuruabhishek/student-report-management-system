Here is the same README **without emojis before the headings**:

---

# Student Management System (C Project)

This project is a **console-based Student Management System** written in **C language**.
It includes **login authentication with multiple roles** and **full CRUD operations** for student records.

---

## Features

### Login System

Supports four user roles with different permissions:

* **ADMIN** → Full access (Add, Display, Search, Update, Delete)
* **USER** → View all students
* **STAFF** → Search students only
* **GUEST** → View all students

Authentication details are stored in `credentials.txt`.

---

## Student Module

Student records include:

* Roll Number
* Name
* Marks

Operations:

* Add Student
* Display All Students
* Search Student by Roll No
* Update Student
* Delete Student

Data is stored in `student.txt`.

---

## Project File Structure

```
project-folder/
│
├── main.c                 # Main source code
├── student.txt            # Student database (auto created)
├── credentials.txt        # Login credentials
└── README.md              # Documentation
```

---

## How to Run

1. Open any C compiler (e.g., **Dev-C++**, **CodeBlocks**, **VS Code**).
2. Add all `.c` files in the project.
3. Make sure the file `credentials.txt` exists with sample data like:

```
admin admin123 ADMIN
user user123 USER
staff staff123 STAFF
guest guest123 GUEST
```

4. Compile and Run.

---

## Technologies Used

* **C Programming Language**
* File Handling (`student.txt`, `credentials.txt`)
* Input Validation
* Role-Based Access Control

---

## Highlights

* Secure password input using `getch()`
* Validations for:

  * Alphabets only
  * Alphanumeric only
  * Float validation
* Uses temporary file method for safe update/delete
* Clean modular code structure


