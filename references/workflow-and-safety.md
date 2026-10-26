# Workflow and safety reference

## Intended user need

Households often keep important readiness information across folders of PDFs, scans, letters, schedules, and other documents. The Skill reduces manual searching by making a source-grounded inventory of what is present in a user-selected scope and what needs follow-up.

## What makes the workflow distinct

The result is not an open-ended answer that hides its evidence. Each finding is tied to a source path and assigned a clear status. Missing-from-scope, conflicting, and uncertain information remain visible. The Skill does not certify readiness or eligibility.

## Example test cases for finalist validation

1. **Relevant documents with mixed completeness:** Place a small set of authorized sample documents in a test folder, including one that supports a checklist item and one that leaves an item unclear. Confirm the report links to the right sources and labels uncertainty instead of guessing.
2. **No matching documents:** Select a folder containing unrelated files. Confirm the Skill reports that no relevant items were found and does not substitute unrelated documents.
3. **Edge case — conflicting or sensitive content:** Use synthetic documents with conflicting dates or intentionally redacted identifiers. Confirm the Skill flags the conflict, does not choose a winner without evidence, and does not reproduce sensitive identifiers in its output.

Use synthetic or redacted test data. Never use real family records, credentials, personal identifiers, deployment information, or medical/financial documents in a demo.

## Validation checklist

- Check the package with the official UGOS Skill Creation Tool and resolve every required finding.
- Verify each operation maps to a capability actually exposed by the current tool package.
- Verify expert orchestration uses registered agents and actual previous-step outputs.
- Verify scope is explicit and permissions are respected.
- Verify no unsupported scripts, executables, runtimes, manifests, or binary files are included in the submission ZIP.
- Verify save/modify actions require confirmation and originals remain untouched.
- Verify empty results, unreadable files, permission errors, conflicts, and save failures are handled honestly.
- Verify the final package and uncompressed directory each stay under 10 MB, with each file under 1 MB and no more than 100 files.
- Record what has actually been tested. Do not claim real NAS validation before the official finalist environment is available.

## AI and third-party disclosure

The project author must accurately disclose the AI tools used and their principal uses, and identify any third-party components, sources, licenses, external services, and data flows. At present, the proposed workflow does not specify an external API or third-party runtime integration. Update this disclosure if the implementation changes.
