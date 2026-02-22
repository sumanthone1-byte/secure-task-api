# 🔐 Secure Task Management API

A production-style backend API built using FastAPI with JWT authentication and user-based task management.

This project demonstrates real-world backend engineering concepts including authentication, protected routes, ORM usage, and per-user data isolation.

---

## 🚀 Tech Stack

- Python 3.12
- FastAPI
- SQLAlchemy (ORM)
- SQLite
- JWT (python-jose)
- Passlib (bcrypt)
- Uvicorn

---

## 📁 Project Structure

```
taskapi/
│
├── main.py        # API routes and authentication logic
├── models.py      # SQLAlchemy database models
├── database.py    # Database configuration
├── schemas.py     # Pydantic request/response models
├── auth.py        # Password hashing and JWT utilities
└── test.db        # SQLite database (auto-created)
```

---

## 🔧 Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/yourusername/taskapi.git
cd taskapi
```

### 2️⃣ Create Virtual Environment

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3️⃣ Install Dependencies

```bash
pip install fastapi uvicorn sqlalchemy passlib[bcrypt] python-jose bcrypt==4.0.1
```

---

## ▶️ Run the Application

```bash
uvicorn main:app --reload
```

Open in browser:

```
http://127.0.0.1:8000/docs
```

Interactive Swagger UI will appear.

---

## 🔑 Authentication Flow

1. Register a user using `/register`
2. Login using `/login`
3. Copy the returned JWT token
4. Click **Authorize** in Swagger
5. Paste only the raw token (Swagger automatically adds `Bearer`)
6. Access protected endpoints

---

## 📌 API Endpoints

### 🧾 Authentication

- `POST /register`  
  Create a new user account.

- `POST /login`  
  Authenticate user and receive JWT access token.

---

### ✅ Tasks (Protected Routes)

- `POST /tasks`  
  Create a new task (requires authentication).

- `GET /tasks`  
  Retrieve tasks belonging to the authenticated user.

- `PUT /tasks/{task_id}`  
  Mark a specific task as completed (user-owned only).

---

## 🔐 Security Features

- Passwords hashed using bcrypt
- JWT-based authentication
- Protected routes using dependency injection
- User-specific data isolation
- Proper HTTP status handling (400, 401, 404)

---

## 📊 Example Usage

### Register

```json
{
  "username": "user1",
  "password": "password123"
}
```

### Login

```json
{
  "username": "user1",
  "password": "password123"
}
```

### Create Task

```json
{
  "title": "Build secure backend"
}
```

---

## 🎯 Learning Outcomes

This project demonstrates:

- REST API design
- JWT authentication implementation
- Secure password handling
- SQLAlchemy ORM usage
- Dependency injection in FastAPI
- Backend security best practices
- Per-user authorization logic

---

## 📌 Possible Improvements

- Role-based access control
- Pagination support
- Docker containerization
- PostgreSQL integration
- Deployment to cloud (Render / Railway)
- Environment-based configuration

---

## 👨‍💻 Author

Backend engineering practice project built using FastAPI to demonstrate authentication, authorization, and secure API development.