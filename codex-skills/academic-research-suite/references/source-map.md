# Source Map

The Codex skill is a compact router. The repository's detailed protocol content remains in the existing source files.

## Primary Skill Sources

| Lane | Source File | Load When |
|---|---|---|
| `deep-research` | `deep-research/SKILL.md` | Research, fact-checking, evidence synthesis, systematic review |
| `academic-paper` | `academic-paper/SKILL.md` | Paper planning, drafting, abstract, revision, formatting |
| `academic-paper-reviewer` | `academic-paper-reviewer/SKILL.md` | Peer review, methodology critique, re-review, calibration |
| `academic-pipeline` | `academic-pipeline/SKILL.md` | End-to-end orchestration and stage management |

## High-Value References

Load only what the selected mode needs:

- Mode registry: `MODE_REGISTRY.md`
- Architecture: `docs/ARCHITECTURE.md`
- Setup: `docs/SETUP.md`
- Performance/cost: `docs/PERFORMANCE.md`
- Cross-model verification: `shared/cross_model_verification.md`
- Handoff schemas: `shared/handoff_schemas.md`
- Material Passport reset: `academic-pipeline/references/passport_as_reset_boundary.md`
- Systematic review: `deep-research/references/systematic_review_protocol.md`
- Semantic Scholar verification: `deep-research/references/semantic_scholar_api_protocol.md`
- Paper structures: `academic-paper/references/paper_structure_patterns.md`
- Writing quality: `academic-paper/references/writing_quality_check.md`
- Citation formats: `academic-paper/references/citation_format_switcher.md`
- Reviewer criteria: `academic-paper-reviewer/references/review_criteria_framework.md`
- Editorial decisions: `academic-paper-reviewer/references/editorial_decision_standards.md`

## Claude-Specific Surfaces

These are useful for compatibility context, but do not execute them as Codex behavior:

- `.claude-plugin/plugin.json`
- `.claude/CLAUDE.md`
- `commands/ars-*.md`
- `hooks/hooks.json`
- top-level `agents/*.md` symlinks
