---
name: academic-research-suite
description: Academic Research Skills router for Codex. Use when the user asks for academic research, literature review, systematic review, paper planning, manuscript drafting, peer review, reviewer-response revision, citation checks, format conversion, AI disclosure, integrity verification, or an end-to-end research-to-publication workflow. Recognize ars-* aliases such as ars-plan, ars-full, ars-lit-review, ars-review, ars-revision, ars-citation-check, ars-format-convert, ars-abstract, ars-outline, and ars-disclosure.
---

# Academic Research Suite

Use this skill as the Codex-native entrypoint for the Academic Research Skills repository. Route the request to the smallest workflow that satisfies the user, then load only the reference files needed for that workflow.

## Operating Rules

- Preserve human-in-the-loop academic work: ask for missing research questions, manuscript text, reviewer comments, target venue, citation style, corpus sources, or output format when the workflow cannot proceed safely without them.
- Do not invent citations, source metadata, quotations, statistics, journal policies, or verification results.
- Use current source lookup when the request needs recent literature, source verification, venue policies, legal/regulatory facts, or any fact that may have changed.
- Treat the repository's original Claude skill files as protocol references, not as Codex runtime commands.
- Ignore Claude-specific model pins, slash-command frontmatter, `CLAUDE_PLUGIN_ROOT`, and Claude hook behavior.
- Do not treat legacy `agents/*.md` files as permission to spawn Codex subagents. Follow the active Codex runtime policy for delegation.
- Keep outputs scoped to the selected mode. Prefer a plan/checklist for guided modes and concrete artifacts for production modes.

## Route The Request

Start with `references/routing.md` for mode selection and alias mapping. If the user asks for:

- research, source synthesis, fact-checking, PRISMA, or literature review: use the `deep-research` lane.
- paper planning, outlining, drafting, abstracts, revision, citation checks, formatting, or disclosure: use the `academic-paper` lane.
- peer review, referee report, manuscript critique, methodology review, re-review, or calibration: use the `academic-paper-reviewer` lane.
- full research-to-publication workflow, stage tracking, integrity gates, or process summary: use the `academic-pipeline` lane.

When ambiguous between guided planning and full production, prefer the guided mode first.

## Load Details Lazily

- For mode routing and alias behavior, read `references/routing.md`.
- For mode outputs and expected artifacts, read `references/modes.md`.
- For integrity gates, Material Passport handoffs, and Codex audit boundaries, read `references/integrity-and-audit.md`.
- For the underlying source-of-truth files in this repository, read `references/source-map.md`.

Load original repository files only after selecting a lane and mode. Avoid loading all four legacy `SKILL.md` files at once.

## Output Discipline

For research and review work, separate verified evidence from inference and uncertainty. For writing work, preserve the user's argument and voice; do not silently add claims that lack evidence. For pipeline work, surface stage, required inputs, current artifacts, next decision, and blocking integrity checks.
