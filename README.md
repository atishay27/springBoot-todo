# Spring Boot SQLite CRUD App

A lightweight Task Manager API built with Spring Boot 3 and SQLite.

## Features
- Full CRUD operations for Tasks.
- **SQLite** file-based database (No installation required).
- **Swagger UI** for easy API testing.

## How to Run
1. Clone the repo: `git clone https://github.com/atishay27/springBoot-todo.git`
2. Open in IntelliJ IDEA.
3. Run the `TodoApplication.java` file.
4. Access the API Documentation at: `http://localhost:8080/swagger-ui/index.html`

## API Endpoints
- `GET /tasks` - Get all tasks
- `POST /tasks` - Create a new task
- `PUT /tasks/{id}` - Update a task
- `DELETE /tasks/{id}` - Delete a task