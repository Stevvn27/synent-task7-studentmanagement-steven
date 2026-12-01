# synent-task7-studentmanagement-steven
# Student Management System (CLI)

A command-line Student Management System with persistent file storage built in Python for **Task 7** of the **Synent Technologies Python Development Internship**. This application manages student records through an interactive menu-driven CLI while automatically saving updates to disk.

## Project Overview
The goal of this task is to demonstrate structured data management, CRUD operations (Create, Read, Update, Delete), file handling (`json`), and defensive user input validation in a real-world Python CLI workflow.

## Features
- **Add Student Records:** Register new students with unique Student IDs, names, ages/courses, and grades, preventing duplicate ID entries.
- **View All Students:** Displays all stored student profiles in a clean, readable summary format.
- **Search Student Records:** Quickly look up individual student details by Student ID.
- **Update Student Records:** Modify existing student information (such as name, course, or grade) by Student ID.
- **Delete Student Records:** Remove student entries cleanly with ID verification and validation.
- **Persistent JSON Storage:** Automatically loads existing records on startup and saves every change to `students.json` so data persists between sessions.
- **Graceful Error Handling:** Protects against invalid menu selections, missing files, and non-existent student IDs.

## Tech Stack
- **Language:** Python 3.x
- **Modules:** `json`, `os`
- **Interface:** Command-Line Interface (CLI)

## How to Run
1. Download or clone the repository.
2. Run the script in your terminal:
   ```bash
   python student_manager.py

## Project Structure
```text
synent-task7-studentmanagement-steven/
├── student_manager.py   # Main CLI application script
├── students.json        # Persistent JSON database for student records
└── README.md            # Project documentation
