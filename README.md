# fastapi_blog

A FastAPI blog tutorial project with SQLAlchemy, SQLite, and Jinja2 templates.

## Run locally

1. Install Python 3.13 and uv.
2. Open a terminal in the repository and run:

   ```shell
   uv sync --locked
   uv run fastapi dev main.py
   ```

3. Open http://127.0.0.1:8000/ for the blog or http://127.0.0.1:8000/docs for the API.

The app creates a fresh local SQLite database on startup. Local database files and uploaded media are not included. This is a local learning project, not a production deployment.
