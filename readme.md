# python-student-record-system

A Python project covering functions, lambdas, list comprehensions, file handling (CSV/JSON), virtual environments, and exception handling, featuring a CLI-based Student Record Management System with full CRUD operations.

## Key Objectives

1. **Functions & Comprehensions:** Learn Python functions, parameters, return values, lambda functions, and list comprehensions.
2. **Files & Environments:** Understand file handling operations, working with CSV/JSON formats, and virtual environments (`venv`).
3. **Exceptions & Debugging:** Master exception handling, `try-except-finally` blocks, custom exceptions, and debugging techniques (`logging`).
4. **Capstone Project:** Build the **Student Record Management System** to perform CRUD actions storing data in CSV/JSON.

## Project Structure

```text
python-student-record-system/
├── .gitignore
├── README.md
├── requirements.txt
├── main.py
├── data/
│   └── .gitkeep
├── src/
│   ├── __init__.py
│   └── student_manager.py
└── practice/
    ├── 01_functions_and_lambdas.py
    ├── 02_files_csv_json.py
    └── 03_exceptions_and_debugging.py
```

## Setup & Virtual Environment

```bash
# Clone the repository
git clone https://github.com/<your-username>/python-student-record-system.git
cd python-student-record-system

# Create a virtual environment
python -m venv venv

# Activate the virtual environment
# Windows (PowerShell):
venv\Scripts\Activate.ps1
# macOS/Linux:
source venv/bin/activate

# Run the Student Record Management System
python main.py
```

## Features

* **Add** new student records (ID, name, grade, age)
* **Read / List** all students with optional sorting (`student_id`, `name`, `grade`, `age`)
* **Find** a specific student by ID
* **Update** existing student details
* **Delete** student records
* **Filter** students by minimum grade using list comprehensions
* **Export** records between CSV and JSON formats
* Robust error handling for invalid inputs, duplicate IDs, missing records, and file I/O issues

## Practice Modules

Run any standalone practice script directly:

```bash
python practice/01_functions_and_lambdas.py
python practice/02_files_csv_json.py
python practice/03_exceptions_and_debugging.py
```

## Topics

`python` `cli` `crud` `csv` `json` `exception-handling` `file-handling` `student-management-system`