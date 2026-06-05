# FastAPI + SQLite CRUD API

A simple REST API built with **FastAPI** and **SQLAlchemy** for managing items stored in a local **SQLite** database. It supports full CRUD (Create, Read, Update, Delete) operations.

---

## 🚀 Tech Stack

| Technology | Purpose |
|---|---|
| [FastAPI](https://fastapi.tiangolo.com/) | Web framework for building APIs |
| [SQLAlchemy](https://www.sqlalchemy.org/) | ORM for database interaction |
| [SQLite](https://www.sqlite.org/) | Lightweight local database (`myDB.db`) |
| [Pydantic](https://docs.pydantic.dev/) | Request body validation |
| [Uvicorn](https://www.uvicorn.org/) | ASGI server for running the app |

---

## 📁 Project Structure

```
fastapi_Sql_project-main/
├── main.py          # FastAPI app, routes, and Pydantic schemas
├── models.py        # SQLAlchemy database models
├── database.py      # Database engine and session configuration
├── myDB.db          # SQLite database file (auto-created on first run)
├── venv/            # Python virtual environment
└── README.md        # Project documentation
```

---

## ⚙️ Setup & Installation

### 1. Navigate to the project directory
```powershell
cd "d:\Downloads\fastapi_Sql_project-main\fastapi_Sql_project-main"
```

### 2. Activate the virtual environment
```powershell
# Windows (PowerShell)
.\venv\Scripts\Activate.ps1

# Windows (Command Prompt)
.\venv\Scripts\activate.bat
```

### 3. Install dependencies
```bash
pip install fastapi uvicorn sqlalchemy pydantic
```

### 4. Start the server
```bash
uvicorn main:app --reload
```

The API will be live at: **http://127.0.0.1:8000**

---

## 📖 API Endpoints

### Root
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/` | Health check — returns `{"Ping": "Pong"}` |

### Items (Todos)
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/todos` | Retrieve all items |
| `POST` | `/todos/add_todo` | Add a new item |
| `PUT` | `/todos/update_todo?id={id}` | Update an existing item by ID |
| `DELETE` | `/todos/delete_todo?id={id}` | Delete an item by ID |

---

## 📦 Request Body Schema

For `POST` and `PUT` requests, send a JSON body with the following fields:

```json
{
  "name": "Item Name",
  "category": "Item Category",
  "description": "A brief description of the item"
}
```

> All fields are **required** and must have a minimum length of 1 character.

---

## 🗄️ Database Model

The `items` table in `myDB.db` has the following schema:

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | Integer | Primary Key, Auto-increment |
| `name` | String | Unique, Indexed |
| `category` | String | — |
| `description` | String | — |

The database table is **automatically created** on server startup if it does not already exist.

---

## 🌐 Interactive API Documentation

FastAPI provides auto-generated, interactive API documentation:

- **Swagger UI**: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)
- **ReDoc**: [http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc)

You can test all endpoints directly from the browser using the Swagger UI — no extra tools needed.

---

## 💡 How It Works

1. On startup, the app connects to the local SQLite database and creates the `items` table if missing.
2. Each incoming request gets a fresh database **session** via the `get_db()` dependency, which is automatically closed after the request completes.
3. Request payloads are validated by **Pydantic** before any database interaction occurs.
4. **SQLAlchemy** handles all ORM operations — querying, inserting, updating, and deleting records.

---

## 📝 License

This project is open-source and available for educational purposes.
