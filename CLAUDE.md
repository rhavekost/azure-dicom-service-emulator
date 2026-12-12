# Azure DICOM Service Emulator

Local drop-in replacement for the Azure Health Data Services DICOM Service (DICOMweb v2 + Azure-specific APIs), "like Azurite, but for DICOM". FastAPI + pydicom, PostgreSQL metadata, DCM files on the filesystem. Architecture, endpoint list and "Not Emulated (Yet)" live in `README.md`; don't duplicate them here.

When an instruction here conflicts with the existing code or passing tests, the code and tests win; say which instruction looks stale.

<!-- Reworked 2026-12-12 with the rework-claude-md skill. Path-specific guidance lives in .claude/rules/. -->

## Commands

Python 3.12+ (`requires-python = ">=3.12"`; CI runs 3.12, 3.13 and 3.14). Dependencies come from `pyproject.toml` + `uv.lock`; there is no `requirements.txt`.

| Task | Command |
|---|---|
| Install with dev extras | `uv sync --all-extras` or `pip install -e ".[dev]"` |
| Lint | `ruff check app/ tests/` |
| Typecheck | `mypy app/` |
| Unit + integration tests (no Docker) | `pytest -m "not e2e and not performance"` |
| One test | `pytest tests/unit/services/test_frame_extraction.py::test_extract_single_frame` |
| E2E tests (need a running stack) | `pytest tests/e2e/ -m e2e` (target via `DICOM_E2E_BASE_URL`, default `http://localhost:8080`) |
| Smoke test a running stack | `python smoke_test.py http://localhost:8080` |
| Pre-commit (ruff-format, ruff, mypy, bandit) | `pre-commit run --all-files` |

Before calling work done, run lint, typecheck and `pytest -m "not e2e and not performance"`; that is what CI's `.github/workflows/tests.yml` gates on. CI coverage floors: 85% on Python 3.14, 72% on 3.12/3.13 (3.12/3.13 under-measure async code).

## Testing

- Unit and integration tests run against a per-test SQLite database (`sqlite+aiosqlite`, see `tests/conftest.py`), not Postgres. Postgres-only behaviour needs an e2e test against the real stack.
- `pytest` addopts already include `--cov=app` and `--strict-markers`; every test needs one of the markers declared in `pyproject.toml` (`unit`, `integration`, `e2e`, `slow`, `security`, `performance`).
- Write the test first for new behaviour; add a smoke-test case in `smoke_test.py` for new endpoints.

## Gotchas

- `docker compose up -d` runs the published image `rhavekost/azure-dicom-service-emulator:latest` from Docker Hub, not your working tree (`build: .` is commented out in all three compose files). To exercise local changes in Docker, uncomment `build: .` or `docker build -t azure-dicom-emulator:local .` and point the compose file at that tag.
- All environment-variable reads belong in `app/config.py`; import from it instead of calling `os.getenv()` elsewhere. Tests override `EVENT_PROVIDERS` with `monkeypatch.setenv`, which is why that one is read lazily.
- `app/routers/dicomweb.py` is a backwards-compatibility shim. Real STOW/WADO/QIDO/DELETE code is in `stow.py`, `wado.py`, `qido.py`, `delete.py`, with shared helpers in `_shared.py`. New routers must be registered in `main.py` with `prefix="/v2"`.
- No migrations: the schema is created by `Base.metadata.create_all()` at startup, which never alters existing tables. See `.claude/rules/database.md`.

## Repo etiquette

- Conventional Commits (`feat:`, `fix:`, `test:`, `docs:`, `chore:`). External contributors send PRs against `main`.
- User-visible changes: update the `README.md` API table and the `CHANGELOG.md` `[Unreleased]` section.
- Releases: pushing a `v*.*.*` tag runs `.github/workflows/docker-publish.yml`, which builds and pushes the multi-arch (amd64 + arm64) image to Docker Hub.
