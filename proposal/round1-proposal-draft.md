# Family Readiness Binder — Round 1 Proposal

**UGREEN AI NAS Hackathon 2026**  
**Status:** Static checker passed; NAS runtime testing remains outstanding.

## 1. What does your Skill do?
It reviews documents a user selects on their UGREEN NAS and turns relevant details into a checklist. It shows what the files support, what was not found in the selected folder, and what needs follow-up.

## 2. Who is it for, and what problem does it solve?
It is for households preparing for a move, family transition, or unexpected disruption. Useful information can be spread across many files, making it hard to see what is already documented and what still needs attention.

## 3. What is the solution?
The Skill reviews a user-approved folder, summarizes relevant information, points to source files when available, and flags missing, unclear, or conflicting evidence. It leaves original files untouched.

## 4. What is the main user flow?
The user chooses a folder and explains what they want to check. The Skill searches that scope, reviews relevant documents, shows a draft checklist, and asks before saving a new report.

## 5. How is it different?
It does not offer a generic answer without evidence. Findings are tied to source files where possible, and “not found in this folder” is kept separate from “does not exist.”

## 6. Which UGREEN NAS capabilities does it use?
The bundled capability catalog lists file discovery through `ug-filesystem` and `file-agent`, document review through `ug-document` and `document-agent`, and text saving through `ug-knowledge` and `knowledge-agent`. Saving requires workflow approval.

## 7. What is the technical approach?
The Skill passes actual file paths and results between registered experts, stays within the user-approved scope, and waits for approval before saving the exact report. It does not specify an external API or third-party runtime.

## 8. What has been built and checked?
The Skill and supporting Markdown files are in the project repository. The bundled Uliya Skill Creation Tool v0.7.3 checker, using catalog v2.0.0, returned static-pass with zero errors and zero warnings. This does not prove that it runs on a physical NAS.

## 9. How will it be tested?
Use five synthetic test scenarios: mixed evidence and missing details, no relevant matches, conflicting dates, a sensitive-data placeholder, and save approval. Compare actual outputs with documented expectations, checking source references, uncertainty labels, privacy handling, and approval before saving. The scenarios are defined; NAS runtime testing remains outstanding.


## 10. What are the limits?
Results depend on the files the user selects and what the NAS tools can read. The Skill cannot decide legal, medical, financial, benefits, or military-readiness questions. Runtime testing remains outstanding.

## Round 2 Development Plan
During Round 2, I plan to research suitable AI assistant tools and evaluate how they could improve the Family Readiness Binder workflow.
