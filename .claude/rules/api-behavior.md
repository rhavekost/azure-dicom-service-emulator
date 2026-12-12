---
paths:
  - "app/routers/**"
  - "app/services/**"
  - "app/schemas/**"
  - "tests/integration/**"
  - "tests/e2e/**"
  - "smoke_test.py"
---

# Azure v2 behaviour and DICOM JSON

The emulator's job is parity with Azure DICOM Service v2, not with the DICOMweb spec in general. When the two differ, match Azure.

## STOW-RS (`app/routers/stow.py`)

- Status: 200 if every instance stored; 202 if any warnings or partial success; 409 only when there are hard failures and nothing was stored.
- An all-duplicate POST returns 202, not 409: failure reason 45070 (0xB00E, instance already exists) is a DICOM warning code, so only 0xC-range codes count as hard failures.
- Only required attributes fail an instance. Searchable-attribute problems are warnings (202), reported in the `WarningReason` tag `00081196`. This is POST-only; PUT (upsert) does not emit searchable warnings.

## Other Azure APIs

- Operation status strings use `"succeeded"`, never `"completed"`.
- Change feed entries carry `state` of `current`, `replaced` or `deleted`; sequence numbers only increase; `startTime`/`endTime` filter the window.
- Extended query tags: `status` is `Adding` / `Ready` / `Deleting`, `query_status` is `Enabled` / `Disabled`. The emulator marks new tags `Ready` immediately and completes the reindex operation synchronously.
- UPS-RS subscribe/unsubscribe endpoints are stubs that return 501.

## DICOM JSON (PS3.18 Annex F)

- Tag keys are 8 uppercase hex digits (`"00100010"`); each value is `{"vr": "...", "Value": [...]}`.
- Person names: `{"Alphabetic": "Last^First"}`.
- DS and IS are JSON numbers, not strings; AT values are 8-hex-digit strings; empty items in multi-valued elements become `null`, and an empty element omits `Value` entirely (fixed in #26).

## Adding an endpoint

1. Add the route to the matching router in `app/routers/` (not the `dicomweb.py` shim); register new routers in `main.py` with `prefix="/v2"`.
2. Put non-trivial logic in `app/services/`, request/response models in `app/schemas/`.
3. Write tests first, plus a case in `smoke_test.py`.
4. Update the `README.md` API table and `CHANGELOG.md` `[Unreleased]`.
