<div align="center">

# Family Readiness Binder

### Turn scattered household documents into a clearer next step.

**A privacy-conscious document-organizing Skill for UGREEN AI NAS**

A practical workflow for reviewing a user-selected folder, connecting checklist items to available source evidence, and making uncertainty visible—without changing original files or pretending to make official decisions.

**Private by design · Evidence-led · Human-reviewed · Non-destructive**

</div>

---

## The idea

When a household is preparing for a move, a family transition, or an unexpected disruption, useful information can be spread across letters, forms, plans, and other records. Family Readiness Binder is designed to help turn those selected documents into an organized, reviewable checklist.

The goal is not to make another decision on someone's behalf. It is to help people see **what the reviewed files support, what was not found in the chosen folder, and what still needs a human check.**

## At a glance

| | |
|---|---|
| **Built for** | UGREEN AI NAS / Uliya Skill workflow |
| **Primary task** | Review user-selected documents and prepare a readiness checklist |
| **Evidence standard** | Findings are grounded in available document content; source references are included when returned by the tools |
| **File handling** | Original documents are not edited |
| **Report saving** | Show the proposed report and ask for approval before saving |
| **External transmission** | The intended workflow does not send document contents to an outside service |
| **Current validation** | Static package checks passed; physical NAS runtime testing is still outstanding |

## How it works

```mermaid
flowchart TD
    A["1 · Choose a folder and goal"] --> B["2 · Find relevant documents"]
    B --> C["3 · Review readable content"]
    C --> D["4 · Build an evidence-linked checklist"]
    D --> E["5 · Flag gaps, ambiguity, and conflicts"]
    E --> F["6 · Show the draft report"]
    F --> G{"User approves saving?"}
    G -- "Yes" --> H["Save a new report"]
    G -- "No" --> I["Leave report unsaved"]
    H --> J["Original files remain unchanged"]
    I --> J
```

### Every finding gets a clear status

- **Supported by reviewed files** — the available content provides evidence for the item.
- **Not found in this folder** — the reviewed scope did not surface the information; this does not prove the information does not exist elsewhere.
- **Unclear or conflicting** — the available evidence is incomplete, ambiguous, or inconsistent.
- **Needs human verification** — a person should confirm the detail with the relevant source or provider.

## Built around trust, not overclaiming

Family Readiness Binder is a navigation and organization aid—not an eligibility engine, compliance certificate, or substitute for professional advice.

- **Scope stays explicit.** Review only the folder the user selected; do not quietly expand to unrelated files.
- **Evidence stays traceable.** Connect findings to source files when the available tools return those references.
- **Uncertainty stays visible.** Missing evidence is not presented as proof that something does not exist.
- **The user stays in control.** Ask before saving a report.
- **Originals stay intact.** Do not delete, move, rename, overwrite, share, or send documents elsewhere.

### Sensitive information

Do not enter passwords, Social Security numbers, bank details, full medical records, deployment dates, unit locations, or other sensitive details into prompts or demonstration materials. Use synthetic or redacted documents when testing or presenting the project.

## Project status

<details>
<summary><strong>Validation details</strong></summary>

The Skill and workflow reference passed the bundled Uliya Skill Creation Tool **v0.7.3** static checker against capability catalog **v2.0.0**, with **zero errors and zero warnings**.

This confirms the package passed that static check. It does **not** establish that the workflow has run successfully on a physical UGREEN NAS. Runtime testing in the official environment remains outstanding.

</details>

## Explore the project

| File | What you'll find |
|---|---|
| [SKILL.md](SKILL.md) | The Skill's workflow instructions and boundaries |
| [Workflow guidance](references/workflow-guidance.md) | Evidence handling, privacy guidance, and testing approach |
| [Workflow and safety reference](references/workflow-and-safety.md) | Safety checks, test cases, and submission checks |
| [Round 1 proposal draft](proposal/round1-proposal-draft.md) | Draft responses to the ten Round 1 proposal questions |

## Official resources

- [UGREEN Hackathon Starter Kit](https://ai.ugreen.com/pages/hackathon-starter-kit)
- [Official Hackathon Rules](https://ugreenhackathon.devpost.com/rules)

## Round 1 submission reminder

Prepare the Skill ZIP with **SKILL.md** and its directly linked Markdown references, plus a separate proposal PDF containing ten answers within the official **500-word total limit**. Recheck the current rules for packaging and file-size requirements before submitting.

---

<div align="center">

**Organize the evidence. Make the gaps visible. Keep the person in control.**

</div>
