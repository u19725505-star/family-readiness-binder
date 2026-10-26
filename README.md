# Family Readiness Binder

**A privacy-conscious UGREEN AI NAS Skill concept for organizing household-readiness documents.**

Family Readiness Binder helps a household review a user-selected folder of existing documents, build a source-grounded checklist, and identify items that are missing, incomplete, or need human verification. It is intended to reduce the effort of preparing for transitions and unexpected disruptions—not to make legal, financial, medical, military, or benefits decisions.

## Why a NAS?

The source documents already live in a household's own storage. The intended workflow uses only user-authorized files and supported UGOS file/document capabilities, and produces a reviewable summary instead of silently changing source material or sending it to an outside service.

## Intended workflow

1. The user selects or clearly identifies a folder they are authorized to use.
2. The Skill searches only that scope for relevant documents.
3. It extracts only information needed for a user-approved readiness checklist and links each finding to its source file.
4. It separates **found**, **not found**, **unclear**, and **needs human verification**; absence from the selected folder is never treated as proof that something does not exist.
5. It previews the report and asks before saving a new report or changing any files.
6. It leaves original files untouched.

## Safety boundaries

- Do not ask for passwords, account credentials, Social Security numbers, bank details, medical records, deployment dates, unit locations, or other highly sensitive information.
- Do not infer eligibility, certify readiness, give legal or medical determinations, or contact agencies.
- Do not move, rename, delete, overwrite, share, or transmit files without explicit confirmation.
- If no relevant files are found, say so and stop rather than substituting unrelated files.
- Do not claim NAS runtime validation until tested in the official finalist environment.

## Project status

This repository is the working development record. The Skill and proposal are **AI-assisted working drafts**, not validated submission artifacts. The entrant must personally review, revise, and understand all materials, use the official UGOS Skill Creation Tool to validate the Skill, and disclose AI tools and their uses as required by the rules. Confirm exact supported operations against the current Starter Kit before packaging.

## Files

- [SKILL.md](SKILL.md) — Skill entry point draft.
- [Workflow and safety reference](references/workflow-and-safety.md) — detailed behavior and edge cases.
- [Official UGREEN Hackathon Starter Kit](https://ai.ugreen.com/pages/hackathon-starter-kit)
- [Official Hackathon Rules](https://ugreenhackathon.devpost.com/rules)
- [UGREEN Skill Creation Tool / starter package](https://ai.ugreen.com/pages/hackathon-starter-kit)

## Round 1 reminder

The official rules specify a ZIP containing `SKILL.md` and optional linked Markdown references, plus a separate proposal PDF with ten substantive answers totaling no more than 500 English words. The ZIP and uncompressed package must each be no larger than 10 MB. A public repository link and demo video are not required for Round 1. The official rules take precedence over conflicting promotional summaries. This repository has not yet been validated in the official creation tool; the exact agent names, operation schemas, and runtime behavior remain to be confirmed.

## AI and third-party disclosure

AI assistance was used during drafting and research. Before submission, document the tools used and their principal uses accurately, verify the applicable rules, and make the final design and revisions your own. No external model/API integration is currently specified. Do not add one without documenting its source, license/terms, and data flow.
