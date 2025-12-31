# Globoticket REST API

This is the demo project for the Pluralsight course "Building a REST API with Python 3". It is a Python-based REST API for a ticketing service called "Globoticket", built with FastAPI and SQLAlchemy.

## About The Project

This project serves event information by combining data from a SQLite database with supplementary YAML files. It's designed to demonstrate the fundamentals of building a RESTful API in Python, including database interaction, data validation, and serving web requests.

A commit is available for each module of the course:

- [Module 2: Getting Started](https://github.com/codesensei-courses/python_3_rest_api/releases/tag/project-start)
- [Module 3: Creating a datamodel](https://github.com/codesensei-courses/python_3_rest_api/releases/tag/datamodel-start)
- [Module 3 (end): Created database models, added .env](https://github.com/codesensei-courses/python_3_rest_api/releases/tag/datamodel-end)
- [Module 4 (end): Api endpoints and unit tests](https://github.com/codesensei-courses/python_3_rest_api/releases/tag/api-end)
- [Module 5: Exercise: Reading Content from the Filesystem](https://github.com/codesensei-courses/python_3_rest_api/releases/tag/files-start)
- [Module 5: Exercise: Parsing Frontmatter](https://github.com/codesensei-courses/python_3_rest_api/releases/tag/files-parse)
- [Module 5 (end): Fixed the final unit test](https://github.com/codesensei-courses/python_3_rest_api/releases/tag/course-end)

## Getting Started

To get a local copy up and running, follow these simple steps.

### Prerequisites

- Python 3.10+
- [uv](https://github.com/astral-sh/uv)

### Installation

1. Clone this repository:
   ```sh
   git clone https://github.com/codesensei-courses/python_3_rest_api.git
   cd python_3_rest_api
   ```

2. Install the dependencies:
   ```sh
   uv pip install -e ".[dev]"
   ```

## Usage

1. Run the application:
   ```sh
   uv run python runserver.py
   ```
   The API will be available at http://localhost:8000.

2. Run the tests:
   ```sh
   uv run pytest
   ```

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
