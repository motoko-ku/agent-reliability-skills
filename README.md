# Agent Reliability Skills

Two small, composable Agent Skills for making AI-agent work checkable:

- **good-view-protocol** — count independent observations, not derived
  sources. A summary, translation, or second model's take on the same
  material is one view, not corroboration. Includes observation lineage
  labels, available-at time discipline, and postcondition verification
  (REQUESTED → EXECUTED → VERIFIED).
- **fresh-eyes-review** — one fresh-context review of a finished deliverable
  before it goes out, with scope verification and a keep/drop decision based
  on measured benefit over 3–5 runs.

## Why

Agents fail in predictable ways: the same source counted three times as
corroboration, and self-reported success that nobody re-read. Each skill
here is a small gate against one of those failure modes, designed to be
measured and dropped if it only adds ceremony.

## Use

Copy any `skills/<name>/` folder into your agent's skills directory. Each
skill is a single `SKILL.md` with no dependencies.

## Status

Actively maintained and used in daily agent workflows. Pilot measurements
(independent-view counts, fresh-review changed counts) are part of the
skills themselves.

## License

MIT
