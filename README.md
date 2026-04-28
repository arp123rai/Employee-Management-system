# 👨‍💼 Employee Management System

## 📌 Project Overview
This is a full-stack Employee Management System built using Java (Spring Boot) and HTML. It provides a simple interface to manage employee records with full CRUD operations like add, update, edit, and delete employees efficiently.

---

## ✨ Features

- ➕ Add new employee details
- 📋 View all employees in list format
- ✏️ Edit existing employee information
- 🗑️ Delete employee records
- 🔄 Update employee data in real-time
- 🌐 Simple and user-friendly UI using HTML

---

## ⚙️ Functionalities (CRUD Operations)

### 👤 Employee Management
- **Create** → Add new employee
- **Read** → Display all employees
- **Update** → Modify employee details
- **Delete** → Remove employee from system

---

##  Tech Stack

-  Java (Spring Boot)
-  HTML
-  CSS (basic styling)
-  JavaScript (optional)
-  MySQL Database
-  REST APIs

---

##  Project Structure
src/
└── main/
├── java/
│ ├── controller/
│ ├── service/
│ ├── repository/
│ └── model/
│
└── resources/
├── templates/
│ ├── addemp.html
│ ├── editemp.html
│ └── viewemp.html
│
└── application.properties
  Backend Setup
- Open project in Eclipse / VS Code
- Configure MySQL database in `application.properties`
- Run Spring Boot application

---

###  Frontend (HTML pages)
- HTML pages are inside `templates/` folder
- Access through Spring Boot URLs like:
  - `/addemp`
  - `/viewemp`
  - `/editemp`

---

###  Run Project
- Start Spring Boot application
- Open browser:
