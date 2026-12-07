# Du Rove's Wall API

A starter project for a FastAPI authentication and authorization lesson. Students implement the missing authentication handlers and test fixtures for a social wall API backed by SQLite. The provided tests describe the expected behavior and include checks that fail until the exercises are complete.

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
export SECRET_KEY="$(python -c 'import secrets; print(secrets.token_hex(32))')"
python migrate.py
python -m duroveswall
```

Open the [Swagger UI](http://127.0.0.1:8000/docs). The exercises live in [the routes](duroveswall/routes/) and [the test fixtures](tests/conftest.py).

```bash
python -m pytest
```
