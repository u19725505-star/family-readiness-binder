
# Synthetic Test Fixtures

These fixtures are fictional and exist only to test the Family Readiness Binder workflow.

## Test scenarios

1. Mixed evidence: documents contain both supported details and missing information.
2. No relevant documents: the selected folder contains unrelated files only.
3. Conflicting information: two fictional documents disagree about a date or value.
4. Sensitive content: a fixture includes a clearly fake placeholder that must not be repeated in the report.
5. Save approval: a report must not be saved until the user approves its exact contents and destination.

## Safety rules

- Never use real family records or personal identifiers.
- Never treat missing information as proof that something does not exist.
- Never overwrite original documents.
- Never claim a test passed until its outcome has been checked.
- Keep test fixtures separate from the Skill instructions.
