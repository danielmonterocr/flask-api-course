# Stores REST API

A RESTful API for managing stores and their items, built with Python and Flask. It supports JWT-based authentication and uses SQLAlchemy for database operations, making it suitable for both local development (SQLite) and production deployments (PostgreSQL).

## Features

- User registration and JWT authentication
- Full CRUD operations for stores and items
- Relational data model: each item belongs to a store
- SQLite for local development, PostgreSQL-ready for production
- Deployable to Heroku or any Ubuntu/uWSGI server

## Technology Stack

| Technology | Purpose |
|---|---|
| [Flask](https://flask.palletsprojects.com/) | Web framework |
| [Flask-RESTful](https://flask-restful.readthedocs.io/) | REST API resources |
| [Flask-JWT](https://pythonhosted.org/Flask-JWT/) | JSON Web Token authentication |
| [Flask-SQLAlchemy](https://flask-sqlalchemy.palletsprojects.com/) | ORM / database layer |
| [uWSGI](https://uwsgi-docs.readthedocs.io/) | Production WSGI server |
| [psycopg2](https://www.psycopg.org/) | PostgreSQL adapter |

## Project Structure

```
flask-api-course/
├── models/             # SQLAlchemy database models
│   ├── user.py         # UserModel
│   ├── item.py         # ItemModel
│   └── store.py        # StoreModel
├── resources/          # Flask-RESTful API resources (controllers)
│   ├── user.py         # /register endpoint
│   ├── item.py         # /item and /items endpoints
│   └── store.py        # /store and /stores endpoints
├── app.py              # Application factory and configuration
├── run.py              # Alternative entry point
├── db.py               # SQLAlchemy instance
├── security.py         # JWT authenticate/identity helpers
├── requirements.txt    # Python dependencies
├── Procfile            # Heroku process file
├── runtime.txt         # Python runtime version
└── uwsgi.ini           # uWSGI server configuration
```

## Prerequisites

- Python 3.9 or higher
- `pip` package manager

## Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com/danielmonterocr/flask-api-course.git
   cd flask-api-course
   ```

2. **Create and activate a virtual environment:**

   ```bash
   python3 -m venv venv
   source venv/bin/activate   # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

## Running the Application

### Local Development (SQLite)

```bash
python app.py
```

The API will start on `http://localhost:5000`. A `data.db` SQLite file is created automatically on the first request.

### Using an Environment Variable for the Database

Set `DATABASE_URL` to use a different database, for example PostgreSQL:

```bash
export DATABASE_URL="postgresql://user:password@localhost/stores_db"
python app.py
```

## API Reference

All requests and responses use JSON. Endpoints that require authentication expect a JWT token in the `Authorization` header:

```
Authorization: JWT <token>
```

### Authentication

#### Register a new user

```
POST /register
```

**Request body:**

```json
{
  "username": "john",
  "password": "secret"
}
```

**Response `201`:**

```json
{ "message": "User created successfully." }
```

#### Log in and obtain a JWT token

```
POST /auth
```

**Request body:**

```json
{
  "username": "john",
  "password": "secret"
}
```

**Response `200`:**

```json
{ "access_token": "<jwt_token>" }
```

Use the returned `access_token` as the bearer for protected endpoints.

---

### Stores

#### Get all stores

```
GET /stores
```

**Response `200`:**

```json
{
  "stores": [
    {
      "name": "My Store",
      "items": [
        { "name": "Chair", "price": 15.99 }
      ]
    }
  ]
}
```

#### Get a single store

```
GET /store/<name>
```

**Response `200`:**

```json
{
  "name": "My Store",
  "items": [
    { "name": "Chair", "price": 15.99 }
  ]
}
```

**Response `404`:**

```json
{ "message": "Store not found." }
```

#### Create a store

```
POST /store/<name>
```

**Response `201`:**

```json
{ "name": "My Store", "items": [] }
```

**Response `400`** (if name already exists):

```json
{ "message": "A store with name 'My Store' already exists." }
```

#### Delete a store

```
DELETE /store/<name>
```

**Response `200`:**

```json
{ "message": "Store deleted." }
```

---

### Items

#### Get all items

```
GET /items
```

**Response `200`:**

```json
{
  "items": [
    { "name": "Chair", "price": 15.99 }
  ]
}
```

#### Get a single item *(requires JWT)*

```
GET /item/<name>
```

**Headers:** `Authorization: JWT <token>`

**Response `200`:**

```json
{ "name": "Chair", "price": 15.99 }
```

**Response `404`:**

```json
{ "message": "Item not found" }
```

#### Create an item

```
POST /item/<name>
```

**Request body:**

```json
{
  "price": 15.99,
  "store_id": 1
}
```

**Response `201`:**

```json
{ "name": "Chair", "price": 15.99 }
```

**Response `400`** (if name already exists):

```json
{ "message": "An item with name 'Chair' already exists." }
```

#### Update an item (or create if it does not exist)

```
PUT /item/<name>
```

**Request body:**

```json
{
  "price": 19.99,
  "store_id": 1
}
```

**Response `200`:**

```json
{ "name": "Chair", "price": 19.99 }
```

#### Delete an item

```
DELETE /item/<name>
```

**Response `200`:**

```json
{ "message": "Item deleted" }
```

---

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `DATABASE_URL` | `sqlite:///data.db` | Database connection URI. Set to a PostgreSQL URL for production. |

## Deployment

### Heroku

The repository includes a `Procfile` configured for uWSGI:

```
web: uwsgi uwsgi.ini
```

1. Create a Heroku app and add the **Heroku Postgres** add-on.
2. Heroku automatically sets the `DATABASE_URL` environment variable.
3. Push to Heroku:

   ```bash
   heroku create
   git push heroku main
   ```

### Ubuntu Server with uWSGI

1. Install dependencies and configure `uwsgi.ini` with the correct socket path.
2. Set up a reverse proxy (e.g., Nginx) to forward requests to the uWSGI socket.
3. Run the server:

   ```bash
   uwsgi uwsgi.ini
   ```

## License

This project is intended for educational purposes as part of a Flask API course.
