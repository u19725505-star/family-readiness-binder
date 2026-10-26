---
name: family-readiness-binder
description: Review user-authorized household-readiness documents on UGREEN AI NAS and create a source-grounded checklist of found, missing-from-scope, unclear, and human-verification items without modifying originals.
---

# Family Readiness Binder

## Goal

Help a user prepare a practical household-readiness binder from documents they explicitly authorize on their UGREEN NAS. Return a concise checklist with source references and clear uncertainty labels. This Skill is a document-organization aid, not an eligibility decision-maker or professional adviser.

## When to use

Use when the user asks to review a selected folder of household-readiness documents, summarize what the documents establish, or prepare a checklist/report from those documents.

Do not use to make legal, financial, medical, benefits, military-readiness, or emergency-response decisions; to contact third parties; or to search outside the user-authorized scope.

## Required inputs

1. A folder or clearly defined file scope the user is authorized to access.
2. The readiness topic or checklist goal, stated at a general level.
3. Whether the user wants a preview only or wants a new report saved.

If the folder or goal is unclear, ask one concise clarification before searching. Do not request sensitive identifiers or credentials.

## Supported capability boundaries

Use only capabilities exposed by the official UGOS Skill Creation Tool through registered expert agents. The exact agent names and operation syntax must be taken from the installed official package; this draft deliberately does not invent names or CLI commands.

Planned agent orchestration, subject to confirmation in the official tool:

1. A registered file-search/browse expert agent locates candidate files only inside the user-authorized folder. Pass its returned file paths/identifiers directly to the next step.
2. A registered document expert agent reads supported candidate documents and extracts relevant checklist evidence. Use only its actual outputs; preserve source paths and distinguish document statements from verified facts.
3. The Skill synthesizes a checklist from those returned findings, labels uncertainty, and prepares a report preview.
4. Only after the user confirms the preview and destination, use a supported text-saving capability to create a new report. Never overwrite an existing file.

This orchestration is a design proposal, not proof that those exact agent roles or operations exist in the current tool package. During official-tool validation, replace this description with the actual registered agents and supported operations, or remove any step the tool does not support. If a required operation is unavailable, explain the limitation and stop that step.

Do not use scripts, executables, general-purpose runtimes, shell commands, direct unauthorized NAS access, undisclosed downloads, or external services.

## Workflow

1. **Discover and confirm capabilities.** Use only the official tool's documented discovery mechanism. If its available agents and operations have not been inspected, do not proceed as if runtime capabilities were confirmed.
2. **Confirm scope.** Identify the exact folder or files and the general checklist goal. Treat the user's authorization as limited to that scope.
3. **Find candidate documents.** Use the supported file-search/browse capability. Retain the actual paths or identifiers returned by the tool. Do not broaden the search silently.
4. **Read relevant sources.** Use supported document-reading or extraction capabilities on the returned files. Use the actual output from each preceding step; do not guess file names or substitute unrelated documents.
5. **Extract cautiously.** Record only facts relevant to the requested checklist. For each finding, include its source file and a brief explanation. Distinguish a statement found in a document from an independently verified fact.
6. **Reconcile.** Group results into:
   - **Found in selected files**
   - **Not found in selected scope**
   - **Unclear or conflicting**
   - **Needs human verification**
   
   “Not found in selected scope” never means the item does not exist. If sources conflict, show the conflict and both source references; do not silently choose one.
7. **Prepare a draft report.** Include the scope searched, date of review if reliably available, findings, source paths, uncertainties, and suggested next steps. Keep recommendations general and grounded in the files. Do not claim that the household is legally eligible, fully prepared, or officially compliant.
8. **Ask before saving.** Show the report preview and ask for confirmation before creating a new file. Confirm the destination. Never overwrite an existing file. If the destination already exists or the save operation is unsupported, stop and ask the user how to proceed.
9. **Verify the result.** If a save is confirmed and supported, report the exact returned destination and whether the operation succeeded. If it fails, describe the failure without claiming a report was saved.

## Output format

Use these sections:

1. **Scope reviewed** — the user-authorized folder/files and the general goal.
2. **Findings** — concise bullets with source paths.
3. **Gaps in this folder** — items not found in the selected scope, clearly labeled as such.
4. **Unclear or conflicting information** — source references and what requires review.
5. **Human verification** — questions the user should confirm with the relevant provider or qualified professional.
6. **Next step** — preview only, or a proposed new report awaiting confirmation.

## Privacy and safety

- Never ask for or reproduce passwords, API keys, account credentials, Social Security numbers, bank details, full medical records, deployment dates, unit locations, or similarly sensitive information.
- If such information appears in a document, do not copy it into the report. Tell the user in general terms that sensitive content was encountered and ask whether to exclude that source.
- Do not transmit user files or extracted content to an external service. No third-party API or remote model is part of this Skill's specified workflow.
- Do not delete, move, rename, overwrite, share, email, or externally transmit files.
- Do not make legal, financial, medical, benefits, military, or emergency determinations.
- If the user describes immediate danger, stop the document workflow and direct them to local emergency services or the appropriate trusted support channel.

## Failure handling

- **No matching files:** Say no relevant files were found in the selected scope and stop. Do not substitute unrelated content.
- **Unreadable or unsupported file:** Name the file if safe to do so, explain the limitation, and continue only with other relevant readable files in the authorized scope.
- **Conflicting or incomplete evidence:** Label it clearly; do not infer missing facts.
- **Permission denied or scope unclear:** Stop and ask the user to clarify or authorize access.
- **Save capability unavailable:** Provide the report in the response and explain that saving was not supported.
- **Any unsupported operation:** Do not improvise commands or use an alternative execution path. Explain the limitation and stop.

## References and disclosures

- See [workflow and safety reference](references/workflow-and-safety.md) for test cases, validation steps, and project boundaries.
- Third-party runtime components and external APIs: none are intentionally specified in this draft. UGREEN's official UGOS Skill Creation Tool and its registered agents are required platform tooling, not bundled third-party code.
- AI assistance disclosure: ChatGPT was used to help research the public hackathon requirements and draft/revise this Skill and its supporting documentation. The entrant must review and revise the final materials and ensure this disclosure accurately reflects all tools used.

## Completion criteria

The task is complete only when the report identifies the scope reviewed, presents source-grounded findings and uncertainty labels, avoids unsupported conclusions, and accurately states whether a new report was saved. A preview without user approval must not be described as saved.
