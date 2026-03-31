# Campus Course & Records Manager (CCRM)

A console-based Java SE application developed as part of the Bring Your Own Project (BYOP) to manage student records, course enrollments, grades, and transcripts in an organized and efficient manner.

---

## Project Details

* Name: Archi Israni
* Registration Number: 24BHI10003
* Course: CSE2006 – Programming in Java
* Semester: Winter 2025–26
* Faculty: Dr. E. Nirmala

---

## Project Overview

The Campus Course & Records Manager (CCRM) is designed to provide a structured solution for managing academic data within an institution. The system allows users to maintain student records, manage courses, track enrollments, and record grades through a modular and scalable design.

---

## Problem Statement

Managing student records, course data, and academic performance manually can lead to inefficiencies, errors, and lack of proper organization.

This project addresses the need for a centralized system that enables:

* Efficient management of student and course information
* Easy tracking of enrollments
* Structured recording and retrieval of academic performance

---

## Features

* Student Management (add, update, deactivate)
* Course Management (create, update, assign instructor)
* Enrollment System (enroll and manage course registrations)
* Transcript Management (record and display grades)
* CSV Import/Export (data persistence)
* Backup System (timestamped backups of data)
* Modular Architecture for better maintainability

---

## Technologies Used

* Java SE (JDK 17 or higher)
* Java Collections Framework
* Java NIO (File Handling)
* Object-Oriented Programming (Encapsulation, Inheritance, Abstraction, Polymorphism)

---

## Project Structure

```text
src/
 └── edu/ccrm/
      ├── domain/        # Core classes (Student, Course, etc.)
      ├── service/       # Business logic
      ├── io/            # File handling (CSV, backup)
      ├── config/        # Configuration classes
      └── cli/           # Main application (MainApp.java)
```

---

## How to Run

1. Ensure Java JDK 17 or higher is installed

2. Clone the repository

```bash
git clone https://github.com/archiay/Campus-Course-Records-Manager.git
```

3. Compile the project

```bash
javac -d bin src/edu/ccrm/cli/MainApp.java
```

4. Run the application

```bash
java -cp bin edu.ccrm.cli.MainApp
```

---

## Sample Output

Include screenshots of:

* Program execution
* Student addition
* Enrollment process
* Transcript output

---

## Concepts Implemented

* Encapsulation through private fields and accessors
* Inheritance using base and derived classes
* Abstraction using abstract classes
* Polymorphism through method overriding
* Use of collections (List, Map)
* File handling using CSV and Java NIO

---

## Conclusion

The Campus Course & Records Manager demonstrates the application of core Java concepts in solving a real-world problem related to academic data management. The project emphasizes clean design, modular structure, and practical implementation of programming principles.

---

## References

* Oracle Java Documentation
* Java Tutorials (Oracle)
* Course Materials – CSE2006
