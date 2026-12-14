# Expected audit of the synthetic fixtures

The raw fixtures intentionally contain the following conditions:

- one blank enrollment identifier
- one duplicate participant with a more complete replacement row
- two enrollment records without a valid site mapping
- one out-of-range baseline score
- one enrollment record with an unparseable required date
- one duplicate service event
- two implausible service durations
- service events associated with ineligible or unknown participants
- one service before enrollment
- one out-of-range outcome
- one outcome before enrollment
- one duplicate outcome record
- two follow-ups for one participant, with the latest retained

A successful run should produce an eligible cohort containing P001, P002, P003, P007, P008, P009, P010, P011, and P012. P001's June assessment should be retained as the latest valid outcome, and P007's pre-enrollment service and assessment should not contribute to participant features.

The automated tests assert those high-value conditions rather than merely checking whether files were created.

## Source reconciliation

The R workflow stops before writing the cohort unless every source balances:
**received = kept + deduplicated + quarantined + other exclusions**.
Do not add the rows together: their units are enrollment records, services
and assessments, respectively.

| Synthetic input | Received | Kept | Deduplicated | Quarantined | Other exclusions |
|---|---:|---:|---:|---:|---:|
| Enrollment | 15 | 9 | 1 | 2 | 3 |
| Service events | 19 | 11 | 1 | 0 | 7 |
| Assessments | 14 | 8 | 1 | 0 | 5 |

**What if two dates break?** On temporary copies, the [regression test](../tests/test_schema_drift.R)
changes event E001 to `2026-01-20extra` and assessment A003 to `2026-02-30`.
The source counts and enrollment cohort stay fixed. Kept services fall from
11 to 10 and participants with follow-up from 8 to 7. SVC-06 and OUT-07
now each account for one quarantined row. These changes signal a source
problem, not evidence of declining engagement or follow-up.

Run `Rscript tests/test_schema_drift.R` to reproduce both cases. The same suite
tests several blank keys, malformed keys, empty dates and overlapping failures.
