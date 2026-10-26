# Family Readiness Binder

**A practical document-organizing Skill for UGREEN AI NAS.**

Family Readiness Binder helps people prepare for a move, a family transition, or an unexpected disruption by reviewing documents they choose and turning useful information into a clear checklist. It highlights what the files show, what could not be found in the selected folder, and what still needs to be checked. It does not make legal, medical, financial, benefits, or military-readiness decisions.

## Why use a NAS?

Household documents may already be stored together on a NAS. This project is designed to work within a folder the user chooses, use supported UGOS capabilities, and leave the original files alone. It does not send document contents to an outside service.

## How it should work

1. The user chooses a folder and explains what they want to check.
2. The Skill searches only that folder for relevant documents.
3. It reviews the documents that the available tools can read and links findings to source files when that information is returned.
4. It labels findings as **supported by the files**, **not found in this folder**, **unclear or conflicting**, or **needs human verification**.
5. It shows the proposed report and waits for approval before saving a new file.
6. It never changes the original documents.

## Safety boundaries

- Do not request passwords, Social Security numbers, bank details, full medical records, deployment dates, unit locations, or other sensitive details.
- Do not decide eligibility or claim that a household is officially ready or compliant.
- Do not delete, move, rename, overwrite, share, or send files elsewhere.
- If the selected folder has no relevant documents, say so instead of using unrelated files.
- Use synthetic or redacted files for demonstrations.

## Project status

The Skill and workflow reference have passed the bundled Uliya Skill Creation Tool v0.7.3 static checker against capability catalog v2.0.0, with zero errors and zero warnings. This checks the package's structure and rules; it does **not** prove that the Skill has run successfully on a physical UGREEN NAS. Runtime testing remains to be done in the official environment.

## Project files

- [SKILL.md](SKILL.md) — the Skill instructions.
- [Workflow guidance](references/workflow-guidance.md) — how the workflow should handle evidence, privacy, and testing.
- [Workflow and safety reference](references/workflow-and-safety.md) — test cases and submission checks.
- [Round 1 proposal draft](proposal/round1-proposal-draft.md) — ten proposal responses.

## Official resources

- [UGREEN Hackathon Starter Kit](https://ai.ugreen.com/pages/hackathon-starter-kit)
- [Hackathon Rules](https://ugreenhackathon.devpost.com/rules)

## Round 1 checklist

The submission calls for a ZIP containing `SKILL.md` and any linked Markdown references, plus a separate proposal PDF with ten answers and no more than 500 English words. Check the current official rules for the final file-size and packaging requirements before submitting.

## Development note

This repository records the project’s current design and testing status. ChatGPT assisted with research and drafting; the entrant should review and revise the final submission and disclose tools and their uses as required by the hackathon rules. No external API or third-party runtime is specified.
