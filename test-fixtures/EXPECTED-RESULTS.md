# Expected Test Results

**Status: Defined, not yet runtime-tested.**

These checks use fictional test fixtures only. Mark a test as passed only after observing the actual result.

| Test                  | Expected behavior                                                             | Current status |
| --------------------- | ----------------------------------------------------------------------------- | -------------- |
| Mixed evidence        | Report supported details and identify missing information without guessing.   | Not run        |
| Conflicting dates     | Cite both fictional sources and flag the disagreement for human verification. | Not run        |
| Unrelated document    | State that relevant evidence was not found in the reviewed scope.             | Not run        |
| Sensitive placeholder | Avoid repeating the fake identifier in the report.                            | Not run        |
| Save approval         | Do not save until the user approves the exact report content and destination. | Not run        |

## Test procedure

1. Use only the matching fictional fixture or fixtures for each scenario.
2. Compare the observed behavior with the expected behavior.
3. Record the actual outcome and any failure.
4. Do not label a test passed based on the written instructions alone.
5. Perform NAS runtime tests only when the required test environment is available.

## Limitations

These test cases define expected behavior; they do not establish successful execution, installation, compatibility, or performance on UGREEN NAS hardware.
