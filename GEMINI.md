# Gemini CLI Project Guide

This guide provides instructions for interacting with the Globoticket project using the Gemini CLI.

## Project Overview

This project is a Python-based REST API for a ticketing service called "Globoticket". It is built using the FastAPI framework and SQLAlchemy for database interaction. The application serves event information by combining data from a SQLite database and supplementary YAML files.

## Key Technologies

-   **Backend:** Python, FastAPI
-   **Database:** SQLite, SQLAlchemy (ORM)
-   **Frontend:** HTML, CSS, JavaScript (Static)
-   **Dependency Management:** uv

## Project Structure

```
.
├── globoticket/         # Core application code
│   ├── api.py           # API endpoints
│   ├── crud.py          # Database CRUD operations
│   ├── database.py      # Database connection and session management
│   ├── frontmatter.py   # Logic for reading YAML files
│   ├── models.py        # SQLAlchemy ORM models
│   └── schemas.py       # Pydantic schemas for data validation
├── product_info/        # YAML files with event details
├── static/              # Frontend assets (HTML, CSS, JS)
├── tests/               # Automated tests
├── .env                 # Environment variables (e.g., database URL)
├── database.ddl         # SQL schema for the database
├── events.db            # SQLite database file
├── pyproject.toml       # Project dependencies and metadata
└── runserver.py         # Application entry point
```

## How to Run the Application

To run the web server, use the following command:

```bash
uv run python runserver.py
```

The API will be available at `http://127.0.0.1:8000`.

## How to Run Tests

To run the test suite, use `pytest`:

```bash
uv run pytest
```

## How to Add a New Feature

When adding a new feature, please adhere to the existing project structure and conventions. For example, a new API endpoint should be added in `globoticket/api.py`, and any new database models should be in `globoticket/models.py`.

If you add a new feature that requires a new python dependency, please add it using `uv add <package-name>`.

Remember to also add tests for your new feature in the `tests/` directory.
