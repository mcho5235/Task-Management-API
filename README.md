# 🧠 Task Management API

A RESTful backend API built with **Java and Spring Boot**, implementing full CRUD functionality and demonstrating core backend development concepts including API design, database integration, and request handling.


## 🚀 Features

- Create a task
- Get all tasks
- Get a task by ID
- Update a task
- Delete a task


## 🛠 Tech Stack

- Java 17
- Spring Boot
- Spring Data JPA
- H2 Database
- Maven


## 📡 API Endpoints

| Method | Endpoint        | Description        |
|--------|----------------|--------------------|
| GET    | /tasks         | Get all tasks      |
| GET    | /tasks/{id}    | Get task by ID     |
| POST   | /tasks         | Create a new task  |
| PUT    | /tasks/{id}    | Update a task      |
| DELETE | /tasks/{id}    | Delete a task      |


## 📦 Example Request

### POST / tasks

```json
{
  "title": "API Example",
  "description": "Spring Boot Practice",
  "completed": false
}
```


## 📥 Example Response

```json
{
  "id": 1,
  "title": "API Example",
  "description": "Spring Boot Practice",
  "completed": false
}
```


## 📂 Project Structure

```
src/main/java/com/minseo/taskapi
├── controller                          # Handles HTTP requests
├── model                               # Defines data structure (Task)
├── repository                          # Handles database operations
```


## 🔄 Application Flow

Client → Controller → Repository → Database (H2)
- Controller handles incoming HTTP requests
- Repository interacts with the database using JPA
- Data is stored and retrieved from the H2 database


## 🗄 H2 Database Console

Access the database at: http://localhost:8080/h2-console

> JDBC URL: jdbc:h2:mem:testdb\
> Username: sa\
> Password: (leave empty)


## ▶️ How to Run

1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/task-management-api.git
```

2. Navigate to the project directory
```bash
cd Task-Management-API
```

3. Run the Application

4. Access the API: http://localhost:8080/tasks


## 🧪 Testing

- Use Thunder Client or Postman
- Test all CRUD endpoints


## 💡 What I Learned

- Building REST APIs using Spring Boot
- Implementing CRUD operations
- Connecting backend to a database using JPA
- Understanding backend architecture (Controller → Repository → Database)
- Handling HTTP requests and responses


## 📌 Future Improvements

- Add authentication (login/signup)
- Replace H2 with MySQL
- Add validation and error handling
- Deploy to cloud (AWS / Render)


