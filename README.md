#CRUD-API-
# CRUD-API-
# LAB-CRUD-API

A database showing students and courses. 
Database is in PHPMyAdmin and can be accessed in Postman. 

# Creating the Database
Apache and MySQL were started in the XAMPP Control Panel.
A database named lab_crud was created with a table students (id, name, email, course, year_level).

# Project Setup
A folder named CRUD_API was created.
Inside VS Code, the following files and folders were set up: server.js, config/db.js, routes/studentRoutes.js, controllers/studentController.js, .env, and .gitignore.
The project was tested using /api/health, which returned "status": "ok", "db": "connected".

# Implementation
Controller functions (createStudent, getStudents, getStudentById, updateStudent, deleteStudent) were added.
Endpoints and routes were mapped and connected to the corresponding controller functions.

# Postman Testing
Both students and courses databases were tested with the environment baseUrl = http://localhost:3000/api.
All CRUD endpoints (POST, GET, PUT, DELETE) were tested successfully, including negative test cases.
