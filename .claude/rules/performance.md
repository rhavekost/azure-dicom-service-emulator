---
paths:
  - "app/config.py"
  - "app/services/dicom_parse_worker.py"
  - "app/routers/stow.py"
  - "Dockerfile"
  - "docker-compose*.yml"
  - "tests/performance/**"
---

# Workers, parse pool and benchmarks

## Process model

- The container runs uvicorn with `UVICORN_WORKERS` processes (default 4, set in the `Dockerfile`). Each worker starts its own `ProcessPoolExecutor` of `DICOM_PARSE_WORKERS` subprocesses so pydicom parsing stays off the event loop. Total parse subprocesses is roughly `UVICORN_WORKERS * DICOM_PARSE_WORKERS`.
- `DICOM_PARSE_WORKERS` defaults to `os.cpu_count()`; `DICOM_PARSE_INFLIGHT` (parts in flight per STOW request, bounds peak memory) defaults to twice that.
- `DICOM_PARSE_WORKERS=0` disables the pool and parses inline. Unit tests rely on this; it also helps on tiny hosts where per-process import cost dominates.

Starting points:

| Host | UVICORN_WORKERS | DICOM_PARSE_WORKERS | DICOM_PARSE_INFLIGHT |
|---|---|---|---|
| Laptop (4 cores) | 1 | 4 | 8 |
| Small VM (4 vCPU) | 2 | 2 | 4 |
| Mid VM (8 vCPU) | 4 | 2 | 4 |
| Large VM (16 vCPU) | 4 | 4 | 8 |

## Benchmarks

Run before merging anything that touches the STOW path:

```bash
pytest tests/performance/test_stow_benchmark.py --benchmark-only \
  --benchmark-columns=mean,median,min,max,stddev,rounds --benchmark-autosave
```

- Default runs cover the 50- and 500-instance STOW scenarios. The 5,000-instance one is opt-in with `--run-stow-5k` (registered in `tests/performance/conftest.py`) because one round can take tens of seconds.
- `--benchmark-autosave` writes JSON under `.benchmarks/` in the directory pytest runs from (the repo root, normally). Compare runs with `--benchmark-compare`.
- `test_stow_benchmark.py` runs in-process. `test_qido_perf.py` and `test_stow_perf.py` hit a live service at `http://localhost:8080` and skip when it is not reachable.
