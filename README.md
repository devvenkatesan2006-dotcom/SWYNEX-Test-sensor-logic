# SWYNEX-Test-sensor-logic


# Task 03 — Test Sensor Logic

**Curriculum:** Embedded Systems Internship (V2 / Task 03)

**Project:** Simulated Sensor Monitor

**Data Notice:** All inputs and test examples in this repository are **synthetic/fictional practice data**. No real accounts, production systems, credentials, or personal information are included.

## Overview

This repository tests simulated sensor monitoring logic for:

1. **Normal readings** (`value <= threshold`)
2. **Missing or empty samples** (`value` or `threshold` is blank/`NaN`) — flagged explicitly without silently replacing missing values with `0`
3. **Out-of-range / constraint violations** (`value > threshold`)

The original supplied input (`practice-data.csv`) is kept unmodified.

## Repository Files

| File | Description |
| --- | --- |
| `practice-data.csv` | Original unmodified practice input (24 records, 6 fields). |
| `data-dictionary.csv` | Field definitions and metadata for the practice dataset. |
| `sensor_test.py` | Python script that classifies the 24 original rows and runs the synthetic missing-sample test. |
| `test-results.csv` | Output from running `sensor_test.py` on `practice-data.csv` (adds `logic_result`). |
| `synthetic-missing-check.csv` | Separate synthetic test output for `SYNTH-MISSING-01` demonstrating missing-value handling. |
| `validation-template.csv` | Completed validation table (`T01`–`T03`) with expected results, observed results, pass/fail status, and evidence. |

## Original-to-Output Workflow

```text
practice-data.csv (unmodified, 24 rows)
        │
        ▼
  sensor_test.py  ──► test-results.csv (24 rows + logic_result)
        │
        └──► (separate in-memory synthetic row: SYNTH-MISSING-01)
                  └──► synthetic-missing-check.csv

Manual/script verification ──► validation-template.csv (T01–T03)
```

1. **Input:** Read the unmodified `practice-data.csv` (24 records across `sample_id`, `timestamp`, `sensor`, `value`, `threshold`, `status`).
2. **Classification:** Run `sensor_test.py` to check for missing values first, then compare `value` against `threshold`.
3. **Output:** Save the 24 evaluated rows to `test-results.csv` and the isolated synthetic missing-sample test (`SYNTH-MISSING-01`) to `synthetic-missing-check.csv`.
4. **Validation:** Record expected vs. observed outcomes and evidence references for `T01`–`T03` in `validation-template.csv`.

## Setup

### Prerequisites
- Python 3.x
- `pandas` (`pip install pandas`)

### How to Run
From the repository root folder:

```bash
pip install pandas
python sensor_test.py
```

### Expected Console Output
- `test-results.csv`: **11 `NORMAL`**, **13 `OUT_OF_RANGE`**
- `synthetic-missing-check.csv`: **`SYNTH-MISSING-01`** flagged as **`MISSING_SAMPLE`** (blank/`NaN` preserved)

## Key Results Summary

- **Total records tested (`practice-data.csv`):** 24 (0 duplicate `sample_id` values, 0 missing cells in raw input)
- **Normal (`value <= threshold`):** 11 records (e.g., `SAMPLE-0001`: voltage `42 <= 60`)
- **Out-of-range (`value > threshold`):** 13 records (e.g., `SAMPLE-0021`: temperature `92 > 52`, `SAMPLE-0003`: temperature `71 > 56`, `SAMPLE-0004`: voltage `87 > 48`)
- **Synthetic missing-sample test:** `SYNTH-MISSING-01` (`value = None/NaN`, `threshold = 60`) → `MISSING_SAMPLE`

See `validation-template.csv` for the full `T01`–`T03` expected vs. observed results and evidence pointers.

## Assumptions

- **Constraint rule:** Because `data-dictionary.csv` does not specify fixed numeric min/max bounds or physical engineering units, each row's `threshold` field is used as the upper constraint (`value > threshold` → `OUT_OF_RANGE`, `value <= threshold` → `NORMAL`).
- **Missing-value policy:** Blank or `NaN` entries in `value` or `threshold` are treated as `MISSING_SAMPLE` and are never silently replaced with `0` or interpolated.
- **Data integrity:** `practice-data.csv` is treated as read-only source data; all synthetic test cases are written to a separate file (`synthetic-missing-check.csv`).

## Limitations

- **No missing rows in raw input:** The supplied 24-row `practice-data.csv` contains 0 missing values, so missing-sample behavior is demonstrated using a clearly labeled synthetic row (`SYNTH-MISSING-01`).
- **Simulated environment:** Tests were executed locally/in a sandbox on synthetic data only; no physical sensors, firmware, or production accounts were accessed.
- **Status field consistency:** Some records exceeding `threshold` still carry `status` values of `closed` (e.g., `SAMPLE-0009`, `SAMPLE-0019`) or `open` (e.g., `SAMPLE-0012`, `SAMPLE-0021`). Resolving workflow status mismatches is outside the scope of this logic check.
