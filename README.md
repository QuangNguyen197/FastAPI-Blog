# FastAPI Blog

## Database migrations on Windows

If Alembic fails with an error about psycopg using the Proactor event loop, run migrations with the project virtual environment Python explicitly:

```bash
./.venv/Scripts/python.exe -m alembic revision --autogenerate -m "initial schema"
./.venv/Scripts/python.exe -m alembic upgrade head
```

This project already includes a Windows-compatible Alembic entrypoint in [alembic/env.py](alembic/env.py) so the migration runner uses a selector-based event loop when needed.
