# Routing And Aliases

Use the smallest lane and mode that satisfies the user. When the user is uncertain, wants guidance, or provides a vague topic, choose the guided/Socratic mode before production.

## Codex Aliases

Codex does not use Claude slash-command files. Treat these text aliases as routing hints:

| Alias | Lane | Mode | Use For |
|---|---|---|---|
| `ars-full` | `academic-pipeline` | full pipeline | End-to-end research to final manuscript |
| `ars-plan` | `academic-paper` | plan | Socratic chapter-by-chapter paper planning |
| `ars-outline` | `academic-paper` | outline-only | Detailed outline plus evidence map |
| `ars-abstract` | `academic-paper` | abstract-only | Bilingual abstract and keywords |
| `ars-lit-review` | `academic-paper` or `deep-research` | lit-review | Literature review section or upstream synthesis |
| `ars-revision` | `academic-paper` | revision | Revised draft plus response to reviewers |
| `ars-revision-coach` | `academic-paper` | revision-coach | Revision roadmap and response skeleton |
| `ars-citation-check` | `academic-paper` | citation-check | Citation/reference mismatch and format report |
| `ars-format-convert` | `academic-paper` | format-convert | Markdown, LaTeX, DOCX, PDF, or citation-style conversion |
| `ars-disclosure` | `academic-paper` | disclosure | Venue-specific AI-use disclosure |
| `ars-review` | `academic-paper-reviewer` | full | Full multi-perspective peer review |

## Lane Selection

Choose `deep-research` when the user needs investigation before writing:

- research, deep research, literature review, systematic review, meta-analysis, PRISMA
- evidence synthesis, fact-checking, methodology scan, source verification
- guided research-question development

Choose `academic-paper` when the user needs manuscript production or transformation:

- paper planning, outlining, drafting, abstract writing
- reviewer-response revision, revision coaching
- citation checking, format conversion, AI disclosure

Choose `academic-paper-reviewer` when the user needs a review of an existing manuscript:

- referee report, editorial decision, methodology critique
- re-review after revision
- reviewer calibration against a supplied gold set

Choose `academic-pipeline` when the user wants the orchestrated workflow:

- research -> write -> integrity -> review -> revise -> re-review -> final integrity -> finalize
- mid-entry with an existing manuscript that still needs integrity gates
- process summary, Material Passport state, or cross-stage handoff

## Ambiguity Rules

- If the user says "help me research/write a paper" with no clear research question, use `deep-research` Socratic mode or `academic-paper` plan mode.
- If the user asks for "literature review," determine whether they need upstream evidence synthesis (`deep-research`) or a manuscript section (`academic-paper`).
- If the user asks to "review this paper," use `academic-paper-reviewer`; do not route to `deep-research review` unless they explicitly ask about research-quality investigation rather than peer review.
- If the user has reviewer comments, use `academic-paper revision-coach` before `revision` when they need triage or strategy.
