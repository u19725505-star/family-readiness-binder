# Family Readiness Binder — Round 1 Proposal Draft

**UGREEN AI NAS Hackathon 2026**  
**Status:** Working draft; official-tool validation pending.

## 1. What does your Skill do?
Family Readiness Binder reviews user-authorized household documents on UGREEN AI NAS and drafts a source-linked readiness checklist that clearly separates evidence, gaps, conflicts, and items needing human verification.

## 2. Who is the target user, and what is their problem?
Households preparing for moves, disruptions, or family transitions often have important information spread across documents and struggle to see what is available or still needs follow-up.

## 3. What is your solution?
A privacy-conscious document workflow that inventories a user-selected folder, summarizes only relevant evidence, links findings to source paths, and produces a reviewable checklist without altering originals.

## 4. What is the main user flow?
The user selects an authorized folder and a general readiness goal; the Skill searches and reads only supported file types, groups findings by status, previews a report, and asks before saving a new file.

## 5. How is it different?
Rather than returning an untraceable generic answer, it ties each finding to a source and labels missing-from-scope, unclear, and conflicting evidence separately. It never treats an empty search as proof that a document does not exist.

## 6. Which UGREEN AI NAS features are used, and when?
Planned use is limited to supported NAS file discovery/browsing and document-reading or extraction capabilities for gathering evidence, followed by an approved report-save capability if the official tool exposes one. Exact operations must be confirmed from the official package before implementation.

## 7. What is the technical approach?
SKILL.md defines required inputs, scoped workflow, uncertainty labels, confirmation gates, and failure handling. The final workflow will use only documented UGOS CLI capabilities through registered expert agents, with actual returned paths and outputs passed between steps. No external API or third-party runtime is specified; sensitive data is excluded from reports and never sent externally.

## 8. What has been built, and what remains?
A draft SKILL.md, workflow/safety reference, and repository documentation exist. The official Skill Creation Tool has not been run here, so agent names, operation schemas, package validation, and NAS runtime behavior remain unverified. This is an early draft, not a tested installation.

## 9. How will you test it?
Core test 1: mixed relevant documents produce correctly sourced findings and clear uncertainty labels. Core test 2: an unrelated folder yields a no-match result without substituting files. Edge case: conflicting information or redacted sensitive identifiers are flagged without guessing or reproducing sensitive data.

## 10. What are the known limits, risks, or dependencies?
Accuracy depends on readable, user-authorized source files and capabilities available in the official package. The Skill cannot certify legal, medical, benefits, or military readiness. Tool availability and behavior must be validated in the official environment; use synthetic data for testing.

## AI and third-party disclosure
ChatGPT was used to research public hackathon requirements and draft/revise the Skill and proposal. The entrant must review and revise the final materials and accurately disclose all AI tools used and their principal uses. No third-party runtime or external API is specified in this draft.

## Validation caveat
Confirm every technical statement against the official UGREEN Skill Developer Package and run its validator before submission. Exact registered expert-agent names and CLI operation schemas have not been verified in this draft.
