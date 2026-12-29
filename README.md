# SWYNEX-Test-sensor-logic
test_id,test_case,expected,observed,pass_fail,evidence
T01,Normal input,"Flag SAMPLE-0001 (voltage 42 <= 60) as PASS/NORMAL","Flagged SAMPLE-0001 as NORMAL (11/24 rows normal)",PASS,"test-results.csv row SAMPLE-0001; console log T01"
T02,Missing or empty input,"Flag blank/NaN value as MISSING_SAMPLE without replacing with 0","Flagged SYNTH-MISSING-01 (value='') as MISSING_SAMPLE; raw 24 rows untouched",PASS,"synthetic_missing_check.csv; script stdout showing NaN preserved"
T03,Constraint violation,"Flag SAMPLE-0021 (temperature 92 > 52) as OUT_OF_RANGE","Flagged SAMPLE-0021 as OUT_OF_RANGE (13/24 rows > threshold)",PASS,"test-results.csv rows SAMPLE-0003,SAMPLE-0004,SAMPLE-0021"
