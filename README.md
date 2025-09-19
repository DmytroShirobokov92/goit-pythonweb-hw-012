# 📘 Project Guide

Welcome! This guide provides step-by-step instructions for building, running, and working with the project.

---

## 🚀 Build and Run Docker
To build the containers and start them in the background:
```bash
docker compose up --build -d
```
# Alternative (without -d, to see logs in real time):
```bash
docker compose up --build
```
## 🛠 Database Migrations with Alembic

# Enter the running container:

```bash
docker compose exec web bash
```
#Create a new migration:

```bash
poetry run alembic revision --autogenerate -m "Create contacts table"
```
#Apply the migration:

```bash
poetry run alembic upgrade head
```

## 📑 Swagger Documentation

# Once the server is running, open in your browser:
# 👉 http://localhost:8000/docs

## ⚡ Redis

# Start Redis:

```bash
docker compose up --build -d
```

# Check container status:

```bash
docker compose ps
```

## 🎨 Code Formatting (Black)

# Format the codebase with Black:

```bash
poetry run black .
```

# run unit tests
`poetry run pytest tests/unit/test_user_repository.py -v`
`poetry run pytest tests/unit/test_contact_repository.py -v`
`poetry run pytest tests/unit/test_auth_service.py -v`
`poetry run pytest tests/unit/test_avatar_service.py -v`
`poetry run pytest tests/unit/test_email_service.py -v`
`poetry run pytest tests/unit/test_redis_service.py -v`
`poetry run pytest tests/unit/test_password_service.py -v`
`poetry run pytest tests/unit/test_tokens_service.py -v`

# run integration tests
`poetry run pytest tests/integration/test_auth_routes.py -v`
`poetry run pytest tests/integration/test_contacts_routes.py -v`
`poetry run pytest tests/integration/test_users_routes.py -v`


# to make documentstion 
`poetry run make html`
# run documantation
`cd docs`
macOS: `open build/html/index.html`
Linux: `xdg-open build/html/index.html`
Windows: `start build\html\index.html`

# to check how much you cover your code by test run
`poetry run pytest --cov=./src`

