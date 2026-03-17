# 🧠 Task Management API

A RESTful backend API built with **Java and Spring Boot** for managing tasks.  
This project demonstrates core backend development skills including CRUD operations, database integration, and REST API design.

---

## 🚀 Features

- Create a task
- Get all tasks
- Get a task by ID
- Update a task
- Delete a task

---

## 🛠 Tech Stack

- Java 17
- Spring Boot
- Spring Data JPA
- H2 Database
- Maven

---

## 📡 API Endpoints

| Method | Endpoint        | Description        |
|--------|----------------|--------------------|
| GET    | /tasks         | Get all tasks      |
| GET    | /tasks/{id}    | Get task by ID     |
| POST   | /tasks         | Create a new task  |
| PUT    | /tasks/{id}    | Update a task      |
| DELETE | /tasks/{id}    | Delete a task      |

---

## 📦 Example Request

### POST /tasks

```json
{
  "title": "API Example",
  "description": "Spring Boot Practice",
  "completed": false
}