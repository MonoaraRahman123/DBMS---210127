# DBMS---210127: Unified Student & Task Management Systems

This repository contains two complementary full-stack implementations of a Student and Task (To-Do) Management System, developed for a Database Management Systems (DBMS) coursework. The projects demonstrate the architectural and operational differences between relational (SQL) and non-relational (NoSQL) database systems.

---

## 📊 Paradigm Comparison

The table below outlines the core technical differences between the two implementations:

| Feature | SQL Implementation (`To-Do-list- SQL`) | NoSQL Implementation (`To-Do-list No-SQL`) |
| :--- | :--- | :--- |
| **Database** | MySQL | MongoDB |
| **Data Driver/Access** | Django Object-Relational Mapper (ORM) | PyMongo (Native Python driver) |
| **Authentication** | Django Built-in (Sessions + SQLite/MySQL storage) | Custom Session Authentication (MongoDB-backed) |
| **Password Hashing** | PBKDF2 (Django Default) | Argon2 (via `argon2-cffi`) |
| **API Architecture** | Django REST Framework (DRF) | Django Native JSON Views |
| **Styling Framework** | Bootstrap 5 + Django Crispy Forms | Bootstrap 5 |

---

## 🛠️ Project 1: SQL-Based Implementation (`To-Do-list- SQL`)

An application built with **Django** and **MySQL** that showcases relational integrity, foreign key references, and role-based access control.

### Key Features
- **Role-based Authentication**: Separate layouts and actions for **Admins** and **Students**.
- **Student Record Management**: Complete CRUD operations, client/server-side search, and paginated listings.
- **Task List (To-Do)**: Authenticated users can manage their individual lists, toggle completion status, and apply filters.
- **Analytics Dashboard**: Graphical indicators/summaries showing admin-specific analytics and student-specific profiles.
- **REST APIs**: Full CRUD endpoints using Django REST Framework for integration.

### Relational Database Schema (`student_management_db`)

```sql
-- accounts_user
+---------------+--------------+------+-----+---------+----------------+
| Field         | Type         | Null | Key | Default | Extra          |
+---------------+--------------+------+-----+---------+----------------+
| id            | INT          | NO   | PRI | NULL    | auto_increment |
| username      | VARCHAR(150) | NO   | UNI | NULL    |                |
| email         | VARCHAR(254) | NO   |     | NULL    |                |
| password      | VARCHAR(128) | NO   |     | NULL    |                |
| role          | VARCHAR(10)  | NO   |     | student |                |
| is_superuser  | BOOLEAN      | NO   |     | NULL    |                |
| is_staff      | BOOLEAN      | NO   |     | NULL    |                |
| date_joined   | DATETIME     | NO   |     | NULL    |                |
+---------------+--------------+------+-----+---------+----------------+

-- students_student
+---------------+--------------+------+-----+---------+----------------+
| Field         | Type         | Null | Key | Default | Extra          |
+---------------+--------------+------+-----+---------+----------------+
| id            | INT          | NO   | PRI | NULL    | auto_increment |
| student_id    | VARCHAR(20)  | NO   | UNI | NULL    |                |
| name          | VARCHAR(100) | NO   |     | NULL    |                |
| email         | VARCHAR(254) | NO   | UNI | NULL    |                |
| department    | VARCHAR(100) | NO   |     | NULL    |                |
| phone         | VARCHAR(15)  | NO   |     | NULL    |                |
| address       | TEXT         | NO   |     | NULL    |                |
| user_id       | INT          | YES  | UNI | NULL    | FOREIGN KEY    |
| created_at    | DATETIME     | NO   |     | NULL    |                |
| updated_at    | DATETIME     | NO   |     | NULL    |                |
+---------------+--------------+------+-----+---------+----------------+

-- tasks_task
+---------------+--------------+------+-----+---------+----------------+
| Field         | Type         | Null | Key | Default | Extra          |
+---------------+--------------+------+-----+---------+----------------+
| id            | INT          | NO   | PRI | NULL    | auto_increment |
| title         | VARCHAR(200) | NO   |     | NULL    |                |
| description   | TEXT         | YES  |     | NULL    |                |
| is_completed  | BOOLEAN      | NO   |     | FALSE   |                |
| due_date      | DATE         | YES  |     | NULL    |                |
| user_id       | INT          | NO   | MUL | NULL    | FOREIGN KEY    |
| created_at    | DATETIME     | NO   |     | NULL    |                |
| updated_at    | DATETIME     | NO   |     | NULL    |                |
+---------------+--------------+------+-----+---------+----------------+
```

### Directory Structure
```text
To-Do-list- SQL/
├── config/             # Project-wide configurations & root routing
├── accounts/           # User authentication, profiles, role management
├── students/           # Student details CRUD logic
├── tasks/              # To-Do list operations
├── templates/          # HTML interfaces with Bootstrap layouts
├── schema.sql          # Standard SQL definition file
├── seed_data.py        # Database population script
├── manage.py           # Django execution utility
└── requirements.txt    # Python dependencies list
```

### Setup & Launch
1. Navigate to the folder:
   ```bash
   cd "To-Do-list- SQL"
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Set up database credentials inside `.env`.
4. Run migrations to initialize the schema:
   ```bash
   python manage.py migrate
   ```
5. Seed database & create a superuser:
   ```bash
   python manage.py createsuperuser
   ```
6. Run the server:
   ```bash
   python manage.py runserver 8000
   ```

---

## 🍃 Project 2: NoSQL-Based Implementation (`To-Do-list No-SQL`)

An application built with **Django** and **MongoDB** using direct **PyMongo** integration. This avoids Django's traditional ORM to highlight direct document manipulation.

### Key Features
- **No Django ORM**: Every query, update, and insertion uses raw PyMongo driver commands.
- **Custom Mongo Auth**: Full session-based authentication using custom Mongo queries.
- **Hashed Passwords**: Argon2 secure password hashing implemented inside services.
- **Priority-based Filtering**: Interactive dashboard that allows tasks to be filtered by `high`, `medium`, or `low` priority.

### Document Models (MongoDB Collections)

#### `users` Collection
```json
{
  "_id": "ObjectId",
  "username": "student_test",
  "email": "test@example.com",
  "password": "$argon2id$v=19$m=65536,t=3,p=4$..."
}
```

#### `profiles` Collection
```json
{
  "_id": "ObjectId",
  "user_id": "ObjectId(Reference to users)",
  "name": "Test Student",
  "email": "test@example.com",
  "student_id": "S12345",
  "department": "Computer Science"
}
```

#### `tasks` Collection
```json
{
  "_id": "ObjectId",
  "user_id": "ObjectId(Reference to users)",
  "title": "Complete Django Project",
  "description": "Finish the Student To-Do Manager app with PyMongo.",
  "status": "pending",
  "priority": "high",
  "due_date": "2026-07-18"
}
```

### Directory Structure
```text
To-Do-list No-SQL/
├── student_todo_manager/   # Project settings & root routes
├── core/                   # Main app structure
│   ├── services/           # Direct MongoDB CRUD & Auth services (PyMongo)
│   ├── views/              # View controllers (HTML & JSON responses)
│   ├── static/             # Static styles and client scripts
│   └── templates/          # HTML templates with Bootstrap 5
├── scripts/
│   └── sample_data.py      # Seed data injection script
├── manage.py               # Django execution utility
└── requirements.txt        # Python dependencies list
```

### Setup & Launch
1. Navigate to the folder:
   ```bash
   cd "To-Do-list No-SQL"
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Set up MongoDB URI and configuration parameters in `.env`.
4. Run migrations (Only needed for built-in admin sessions/contenttypes):
   ```bash
   python manage.py migrate
   ```
5. Seed database:
   ```bash
   python scripts/sample_data.py
   ```
6. Run the server:
   ```bash
   python manage.py runserver 8001
   ```

---

## 🔌 API Documentation

Both applications expose APIs for easy integrations.

### SQL REST endpoints (DRF)
- `GET /api/students/` - Retrieve all student records (Admin only).
- `POST /api/students/` - Create a student record (Admin only).
- `GET /api/tasks/` - Retrieve authenticated user's tasks.
- `POST /api/tasks/` - Create a new task for the authenticated user.

### NoSQL API endpoints (Custom JSON Views)
- `GET /api/tasks/` - Fetch all tasks associated with the logged-in user in JSON format.
