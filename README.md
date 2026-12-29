# SWYNEX-Test-sensor-logic
test_id,test_case,expected,observed,pass_fail,evidence
T01,Normal input,"Flag SAMPLE-0001 (voltage 42 <= 60) as NORMAL","Flagged SAMPLE-0001 as NORMAL (11/24 rows normal)",PASS,"test-results.csv row SAMPLE-0001; console log T01"
T02,Missing or empty input,"Flag synthetic blank/NaN value (SYNTH-MISSING-01) as MISSING_SAMPLE without replacing with 0","Flagged SYNTH-MISSING-01 (value='') as MISSING_SAMPLE; raw 24 rows untouched",PASS,"synthetic-missing-check.csv; script stdout showing NaN preserved"
T03,Constraint violation,"Flag SAMPLE-0021 (temperature 92 > 52) as OUT_OF_RANGE","Flagged SAMPLE-0021 as OUT_OF_RANGE (13/24 rows > threshold)",PASS,"test-results.csv rows SAMPLE-0003,SAMPLE-0004,SAMPLE-0021"
import pandas as pd

df = pd.read_csv("practice-data.csv", dtype={"sample_id": str})

def classify_row(row):
    if pd.isna(row["value"]) or pd.isna(row["threshold"]):
        return "MISSING_SAMPLE"
    if row["value"] > row["threshold"]:
        return "OUT_OF_RANGE"
    return "NORMAL"

results = df.copy()
results["logic_result"] = results.apply(classify_row, axis=1)
results.to_csv("test-results.csv", index=False)

# Synthetic missing-sample check (not appended to original practice-data.csv)
synthetic = pd.DataFrame([{
    "sample_id": "SYNTH-MISSING-01",
    "timestamp": "2026-01-02T08:00:00Z",
    "sensor": "voltage",
    "value": None,
    "threshold": 60,
    "status": "open",
}])
synthetic["logic_result"] = synthetic.apply(classify_row, axis=1)
synthetic.to_csv("synthetic-missing-check.csv", index=False)

print(results["logic_result"].value_counts())
print(synthetic[["sample_id", "value", "logic_result"]])
