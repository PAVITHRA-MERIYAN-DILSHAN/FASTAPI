# FastAPI 1-Hour Crash Course

A small FastAPI example project demonstrating basic route definitions, path parameters, Pydantic request models, and JSON responses.

## Features

- Health-style root endpoint
- Integer path parameter example
- Pydantic-powered JSON request body
- Interactive API documentation
- Optional-age user creation payload

## Requirements

- Python 3.14 or newer
- [uv](https://docs.astral.sh/uv/) package manager

## Installation

From the project root:

```powershell
uv sync
```

## Running the API

Start the development server:

```powershell
uv run uvicorn app:app --app-dir .venv --reload
```

The API will be available at:

- Application: http://127.0.0.1:8000
- Swagger UI: http://127.0.0.1:8000/docs
- ReDoc: http://127.0.0.1:8000/redoc

## API Endpoints

### `GET /`

Returns a simple greeting.

Example:

```powershell
Invoke-RestMethod -Uri "http://127.0.0.1:8000/"
```

Response:

```json
{
  "Hello": "World"
}
```

### `GET /user/{user_id}`

Returns the supplied user ID and the Python type used to represent it.

Example:

```powershell
Invoke-RestMethod -Uri "http://127.0.0.1:8000/user/42"
```

Response:

```json
{
  "user_id": 42,
  "type": "<class 'int'>"
}
```

### `POST /users`

Creates a user payload in the response. The payload does not persist data.

Example request body:

```json
{
  "name": "Pavithra",
  "email": "pavithra@example.com",
  "age": 25
}
```

PowerShell example:

```powershell
$body = @{
  name = "Pavithra"
  email = "pavithra@example.com"
  age = 25
} | ConvertTo-Json

Invoke-RestMethod `
  -Method Post `
  -Uri "http://127.0.0.1:8000/users" `
  -ContentType "application/json" `
  -Body $body
```

Response:

```json
{
  "created": true,
  "user": {
    "name": "Pavithra",
    "email": "pavithra@example.com",
    "age": 25
  }
}
```

## Project Structure

```text
Framework/
|-- .venv/
|   `-- app.py          # FastAPI application
|-- src/
|   `-- framework/
|       `-- __init__.py # uv package entry point
|-- pyproject.toml      # Project metadata and dependencies
|-- uv.lock             # Locked dependencies
`-- README.md
```

## Development

The installed dependencies include FastAPI, Pydantic, and Uvicorn. Open `/docs` to test endpoints interactively or `/redoc` to browse the generated reference documentation.