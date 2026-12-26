Digital Controller — Task 01: Specify Logic

Internship: Swynex Technologies — VLSI Design InternshipRepository: digital-controller-task-01

1. Overview

This project specifies and validates the logic for a digital controller based on the 16-row dataset in input/practice-data.csv and the signal definitions in input/data-dictionary.csv. The original input files are kept untouched.

2. Project Files

Input (input/): Contains the untouched raw data (practice-data.csv) and signal definitions (data-dictionary.csv) provided for the task.

Output (output/): Contains the complete 16-row logic specification saved as truth_table.csv.

Decisions (DECISION/): Documents key assumptions in assumption.csv and design choices in design decision.csv.

Validation (validation/): Records the expected versus observed test outcomes and evidence notes in validation_results.csv.

3. Logic Rule

From the 16 rows (T01–T16) in input/practice-data.csv, the output is 1 only when reset = 0, enable = 1, input_a = 1, and input_b = 1 (row T08). In all other cases, the output is 0.

$$
\text{expected\_output} = (\neg \text{reset}) \land \text{enable} \land \text{input\_a} \land \text{input\_b}
$$

4. Basic Rules & Assumptions

Reset (reset = 1): Active-high; always forces output to 0.

Enable (enable = 0): Keeps output at 0 (does not hold previous state).

Valid Inputs: All binary signals must be 0 or 1.

Bad Data Policy: Missing or out-of-range values are flagged (FLAG_MISSING, INVALID_RANGE) rather than silently turned into 0.

5. Validation Results

Summary of checks recorded in validation/validation_results.csv:

test_id

test_case

expected

observed

pass_fail

evidence

T01

Normal input

1

1

PASS

reset=0, enable=1, input_a=1, input_b=1 $\rightarrow$ 1 (matches T08)

T02

Missing or empty input

FLAG_MISSING

FLAG_MISSING

PASS

Blank input_a flagged, not set to 0

T03

Constraint violation

INVALID_RANGE

INVALID_RANGE

PASS

input_a=2 rejected (outside 0/1)

6. Key Notes

All checks cover 1-bit combinational logic only (no clock waveforms or timing delays).

GitHub-friendly .csv and .md formats are used throughout for direct browser preview.
