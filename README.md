# Student Management System (JDBC - Java + MySQL)

## Project Overview

The **Student Management System** is a console-based Java application developed using **JDBC (Java Database Connectivity)** to perform basic database operations. It demonstrates how Java applications can connect to a **MySQL database** and manage records efficiently through a structured approach.

This project allows users to perform essential operations such as adding new students, viewing all student records, updating existing details, and deleting records. It is designed as a beginner-friendly project to understand real-world database interaction using Java.

---

## Objectives

* To implement database connectivity using JDBC
* To perform CRUD operations (Create, Read, Update, Delete)
* To understand structured application design
* To build a simple real-world console-based system

---

## Technologies Used

* **Java (JDK 8 or above)**
* **JDBC API**
* **MySQL Database**
* **MySQL Connector/J (JDBC Driver)**

---

## Project Structure

The project uses a **single-package structure** for simplicity:

```bash
com.sms
├── DBConnection.java   // Handles database connection
├── Student.java        // Model class (Student entity)
├── StudentDAO.java     // Database operations (CRUD)
└── MainApp.java        // Menu-driven interface
```

---

## Database Design

### Database Name:

`student_db`

### Table: `students`

| Column | Type        | Description                        |
| ------ | ----------- | ---------------------------------- |
| id     | INT (PK)    | Unique Student ID (Auto Increment) |
| name   | VARCHAR(50) | Student name                       |
| age    | INT         | Student age                        |
| course | VARCHAR(50) | Course enrolled                    |

---

## Features

* Add new student records
* View all students
* Update student details
* Delete student records
* Simple menu-driven interface

---

## Working Flow

1. The application starts with a console menu.
2. The user selects an operation.
3. `MainApp` handles input and calls `StudentDAO`.
4. `StudentDAO` executes SQL queries using JDBC.
5. `DBConnection` manages database connectivity.
6. Results are displayed on the console.

---

## Key Concepts Used

* JDBC API
* PreparedStatement (for secure queries)
* ResultSet (for retrieving data)
* DAO (Data Access Object) pattern
* Basic exception handling

---

## How to Run the Project

1. Create database:

```sql
CREATE DATABASE student_db;
```

2. Create table:

```sql
CREATE TABLE students (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50),
    age INT,
    course VARCHAR(50)
);
```

3. Add MySQL Connector/J to your project

4. Update credentials in `DBConnection.java`:

```java
private static final String USER = "root";
private static final String PASSWORD = "your_password";
```

5. Compile and run `MainApp.java`

---

## Future Enhancements

* Add search functionality (by ID or name)
* Implement GUI using Java Swing or JavaFX
* Add validation for inputs
* Convert to web-based application (Servlet/JSP)

---

## Academic Use

This project is ideal for students learning:

* Java database connectivity
* CRUD operations
* Basic backend application development

---

## Conclusion

The Student Management System is a simple yet effective project that demonstrates how Java interacts with databases using JDBC. It provides a strong foundation for understanding database-driven applications and serves as a stepping stone toward more advanced software development projects.
