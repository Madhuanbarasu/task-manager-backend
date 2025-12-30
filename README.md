# Task Manager Backend

A simple **Task Manager REST API** built using **Spring Boot**.  
This project demonstrates clean backend architecture with CRUD operations.

---

## 🚀 Features

- Create a task
- Retrieve all tasks
- Update a task
- Delete a task
- API documentation using Swagger UI

---

## 🛠 Tech Stack

- Java 17
- Spring Boot
- Spring Data JPA
- H2 Database
- Swagger (OpenAPI)

---

## 📌 API Endpoints

| Method | Endpoint        | Description         |
|------|----------------|---------------------|
| POST | `/tasks`        | Create a new task   |
| GET  | `/tasks`        | Get all tasks       |
| PUT  | `/tasks/{id}`   | Update a task       |
| DELETE | `/tasks/{id}` | Delete a task       |

---

## ▶️ How to Run

1. Clone the repository
   ```bash
   git clone https://github.com/Madhuanbarasu/task-manager-backend.git
2. Open the project in IntelliJ / VS Code  
3. Run `TaskmanagerApplication.java`  
4. Application runs on:http://localhost:8080
---

## 📄 Swagger UI

After running the application, open:
http://localhost:8080/swagger-ui/index.html

You can test all APIs directly from the browser.

---
---

## 📌 Project Structure

```text
src/main/java/com/madhu/taskmanager
│
├── controller
│   └── TaskController.java        # REST API endpoints
│
├── service
│   └── TaskService.java           # Business logic
│
├── repository
│   └── TaskRepository.java        # Database access layer
│
├── model
│   └── Task.java                  # Entity (database table)
│
└── TaskmanagerApplication.java    # Application entry point




## 🙋 Author

**Madhu Anbarasu**  
Backend Developer (Java | Spring Boot)


