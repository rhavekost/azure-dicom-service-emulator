---
paths:
  - "app/models/**"
  - "app/database.py"
  - "main.py"
---

# Database schema

- There is no migration tool. `main.py`'s lifespan runs `Base.metadata.create_all()`, which creates missing tables but never alters existing ones. A new column on an existing model will not appear in a database that already has the table.
- After changing a model, reset the dev database: `docker compose down -v` removes the `pgdata` and `dicom-data` volumes, then `docker compose up -d`. (`docs/troubleshooting.md` covers resets in more detail, but its `docker volume rm` names don't match the volumes in `docker-compose.yml`.)
- If a model change affects extracted metadata, update the extraction in `app/services/dicom_engine.py` too.
- Tests use SQLite via aiosqlite, so stick to column types and SQL that work on both SQLite and PostgreSQL.
- Inspect the dev database: `docker compose exec postgres psql -U emulator -d dicom_emulator`. Logs: `docker compose logs -f emulator`.
