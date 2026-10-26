# Workflow and safety reference

## The problem

Household information is often spread across letters, PDFs, forms, and other files. Finding out what is already documented—and what still needs follow-up—can take time.

Family Readiness Binder is meant to make that review easier. Every finding should point back to a source when the tool provides one. A missing item in the selected folder must not be presented as proof that the item does not exist.

## Test cases

1. **A folder with useful documents:** Include a few synthetic files, some complete and some unclear. Check that the report uses real source references and does not guess.
2. **A folder with unrelated files:** Check that the Skill reports no relevant matches and does not substitute other files.
3. **Conflicting information:** Use sample files with different values for the same item. Check that the report explains the conflict instead of silently choosing one.
4. **Sensitive information:** Use redacted or synthetic examples. Check that the report does not repeat sensitive identifiers.
5. **Saving a report:** Check that no new report is saved until the user approves both its contents and destination.

Never use real family records, credentials, personal identifiers, deployment details, or medical or financial documents in a demo.

## Before submission

- Run the exact final package through the official Uliya Skill Creation Tool checker.
- Confirm every operation is listed in the current capability catalog and uses the documented registered agent.
- Confirm the workflow stays within the folder authorized by the user.
- Check how empty results, unreadable files, permission problems, conflicting evidence, and failed saves are handled.
- Make sure saving requires approval and source files remain unchanged.
- Recheck the official ZIP, folder, and file limits.
- Record what was actually tested. A static check is not a substitute for a real NAS test.

## Tools and disclosure

The current design uses the capabilities listed in UGREEN's bundled Uliya catalog. It does not specify an outside API or third-party runtime. ChatGPT assisted with research and drafting; disclose that assistance and any other tools used in line with the hackathon rules.
