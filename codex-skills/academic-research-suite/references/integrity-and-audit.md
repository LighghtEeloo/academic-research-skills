# Integrity And Audit Boundaries

Academic Research Skills uses integrity gates to prevent fabricated references, unsupported claims, citation drift, and unverified source claims.

## Core Rules

- Do not claim that a citation, source, quote, statistic, figure, journal policy, or reviewer response is verified unless the relevant evidence was actually checked.
- Distinguish source-retrieved verification from derivative-bibliography or self-consistency checks.
- Preserve uncertainty labels when source access is missing or partial.
- Keep Material Passport handoff data explicit: source provenance, verification state, unresolved risks, and downstream assumptions.

## Integrity Gates

Use Stage 2.5 before external-style peer review and Stage 4.5 before finalization. These gates should check:

- reference existence and metadata consistency
- in-text citation to bibliography matching
- claim-to-source support
- statistics, tables, and figures against supplied data
- plagiarism/self-plagiarism risks when source materials are available
- AI disclosure and venue compliance where applicable

## Codex Audit Wrapper

The repository includes `scripts/run_codex_audit.sh` for external cross-model audit of downstream-agent deliverables. It is not a normal in-session helper.

Follow these boundaries:

- Do not run `scripts/run_codex_audit.sh` from the same Codex session that produced the deliverable being audited.
- Allowed invokers are a human shell, CI, an external second terminal, or a hook/session boundary that is not the producing session.
- If the user asks to audit current-session output, explain the command to run externally or prepare the deliverable bundle; do not simulate an audit pass.
- Never add audit-passed metadata unless matching audit artifacts exist.

The audit wrapper currently supports these audited agent names:

- `synthesis_agent`
- `research_architect_agent`
- `report_compiler_agent`

Read `scripts/run_codex_audit.sh` for exact flags and exit codes only when the user specifically asks to run or configure this audit.
