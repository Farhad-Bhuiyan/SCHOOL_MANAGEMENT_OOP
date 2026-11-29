# School Management System (Python OOP)

A simple **School Management System** developed using Python to practice and demonstrate Object-Oriented Programming (OOP) concepts. This project simulates basic school operations, including student admission, classroom management, teacher assignment, subject management, examinations, and GPA calculation.

## Features

- **School Management:** Create a school and manage multiple classrooms.
- **Student Admission:** Add students to their respective classrooms and automatically generate student IDs.
- **Teacher Management:** Create teachers and assign them to different subjects.
- **Subject Management:** Add multiple subjects to different classrooms.
- **Examination System:** Conduct semester final examinations for students.
- **Automatic Marking:** Teachers evaluate examinations and generate marks randomly.
- **Grade Calculation:** Convert examination marks into letter grades.
- **GPA Calculation:** Calculate students' final GPA based on their subject grades.

## OOP Concepts Implemented

This project demonstrates the following Object-Oriented Programming concepts:

| OOP Concept | Implementation |
|---|---|
| Classes and Objects | School, Person, Student, Teacher, Subject, ClassRoom |
| Inheritance | Student and Teacher inherit from Person |
| Encapsulation | Private student ID using `__id` |
| Property Decorators | Getter and setter for student ID |
| Constructor | `__init__()` methods for initializing objects |
| Method Overriding / Extension | Specialized constructors in child classes |
| Composition / Object Relationships | School manages classrooms; classrooms manage students and subjects |
| Modular Programming | Separate Python files for different classes |

## Project Structure

```text
SCHOOL_MANAGEMENT_OOP/
│
├── main.py
├── school.py
├── person.py
├── classroom.py
├── subject.py
│
└── README.md
```

### File Description

- **main.py:** Main entry point of the application. Creates school objects, students, teachers, classrooms, and subjects, then conducts examinations.
- **school.py:** Contains the School class and school-level operations, including grading and GPA conversion.
- **person.py:** Contains the Person, Student, and Teacher classes.
- **classroom.py:** Handles classroom operations, student enrollment, subject assignment, and semester examinations.
- **subject.py:** Manages subjects, teacher assignments, examinations, and student grade generation.

## Technologies Used

- **Programming Language:** Python
- **Standard Library:** `random`
- **Programming Paradigm:** Object-Oriented Programming (OOP)

No external Python packages are required for the code shared.

## How to Run

**1. Clone the repository**

```bash
git clone <your-repository-url>
```

**2. Navigate to the project directory**

```bash
cd SCHOOL_MANAGEMENT_OOP
```

**3. Run the application**

```bash
python main.py
```

## How the System Works

1. Create a school and initialize classrooms.
2. Add students to their respective classrooms.
3. Create teachers and assign them to subjects.
4. Add subjects to different classrooms.
5. Conduct semester final examinations.
6. Teachers evaluate students and generate marks.
7. The system converts marks into letter grades.
8. Calculate and display each student's final GPA.

## Learning Objectives

The main purpose of this project is to strengthen practical understanding of Python OOP through a real-world-inspired example.

It provides hands-on practice with:

- Designing classes and objects.
- Understanding inheritance and encapsulation.
- Establishing relationships between objects.
- Organizing code into multiple modules.
- Implementing methods that interact with different objects.
- Applying basic grading and GPA calculation logic.

## Future Improvements

Some features that could be added in future versions:

- Student attendance management.
- Persistent data storage using files or databases.
- Student result reports.
- Teacher and student authentication.
- Subject-wise performance reports.
- A graphical user interface (GUI).

---

**Project Type:** OOP Practice Project  
**Language:** Python  
**Status:** Learning Project / Ongoing Development
