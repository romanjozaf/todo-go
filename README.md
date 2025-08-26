# 📝 Go Todo API

A simple RESTful API built with Gin in Go.  
This project implements basic CRUD-like functionality for managing a todo list.

---

## 🚀 Features
- GET /todos – fetch all todos  
- GET /todos/:id – fetch a single todo by ID  
- POST /todos – add a new todo  
- PATCH /todos/:id – toggle a todo’s completed status  

---

## ⚡ Quick Start

### 1. Clone the repo
`git clone https://github.com/YOUR_USERNAME/my-todo-api.git`
`cd my-todo-api`

### 2. Install dependencies
`go mod tidy`

### 3. Run the server
`go run main.go`

By default, the API runs at 👉 http://localhost:9090

---

## 📌 Example Requests

### Get all todos
`curl http://localhost:9090/todos`

### Get a specific todo
`curl http://localhost:9090/todos/1`

### Add a new todo
`curl -X POST http://localhost:9090/todos \`
  `-H "Content-Type: application/json" \`
  `-d '{"id":"4","item":"Write README","completed":false}'`

### Toggle todo status
`curl -X PATCH http://localhost:9090/todos/1`

---

## 🛠 Project Structure
```bash
my-todo-api/
├── main.go        # everything in one file for now
├── go.mod
├── go.sum
└── README.md
```

## 🎯 Next Steps
- Split into packages (/internal/todos/) for cleaner structure  
- Add persistent storage (SQLite/Postgres instead of in-memory slice)  
- Add authentication  
- Deploy with Docker  

---

## 📄 License
MIT
