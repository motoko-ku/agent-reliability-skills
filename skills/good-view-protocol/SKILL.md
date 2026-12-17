---
name: good-view-protocol
description: Count independent observations, not derived sources, when judging corroboration; label observation lineage and verify postconditions.
---

# Good-View Protocol — 관측 독립성과 출처 계보

Inspired by Balestriero & LeCun, "Proving and Improving the Platonic Representation Hypothesis with JEPAs" (arXiv:2610.39302). The paper's mechanism: what a system learns is set by which observations it treats as views of the same reality. Derived views of one observation (summary, translation, rewrite, another model's take on the same text) share the original's nuisance and add no independent evidence. This skill reshapes that principle for an agent that cannot retrain weights. It complements evidence grading (grade = strength, this = independence); it does not replace it.

## Count independent views, not sources

- Before treating multiple items as corroboration, trace each to its root source. Items sharing a root (same disclosure, same press release, same article, same dataset) count as ONE view, however many rewrites exist.
- A summary, translation, or another engine's analysis of the same material is DERIVED, never corroboration. Model diversity is not information diversity: Three different models reading one article is one view with three interpretations.
- A genuine second view observes the same fact through a different channel: counterparty confirmation, official registry vs press report, post-action state re-read vs executor's self-report, later realized outcome vs earlier claim (label the time relation, do not merge).
- Report independence explicitly when it carries weight: "독립 관측 2건 (공시 원문 + 거래 데이터), 파생 기사 5건은 1건으로 계산" style. If only derived views exist, say so and grade accordingly.

## Label the relation, do not merge blindly

When linking observations, name the relation: SAME_FACT, DERIVED_FROM, CORROBORATES, COMPLEMENTS, CONTRADICTS, PRECEDES, REALIZES, SUPERSEDES. A plan and its later realization are PRECEDES/REALIZES, not two confirmations of one fact. Contradictions stay visible as contradictions; never average them into a single claim.

## Time discipline

- Every load-bearing observation carries observed_at and available_at (when it became knowable). A judgment as of time T uses only observations with available_at ≤ T. Post-surge articles never count as pre-surge evidence.
- State claims carry validity: when a newer observation supersedes an older state, keep the old one with its validity end (tombstone rule), never silently overwrite.

## Postcondition verification (execution)

Executor self-report is one derived view of the action, not proof of the resulting state. For consequential actions, separate states: REQUESTED → EXECUTED → VERIFIED / VERIFICATION_FAILED / UNVERIFIED. Verify by re-reading the actual target state through a different path where feasible (message bubble in the room, calendar re-query, file existence + content, settings re-read). UNVERIFIED is reported as unverified, never as success or failure. Verification failure does not auto-trigger re-execution.

## Nuisance separation

Keep observation-specific surface (headline tone, promotional wording, model phrasing) separate from state variables (amounts, dates, counterparties, conditions) in notes and memory. Do not delete nuisance: it is signal for some purposes (sentiment, overheating, tone) and noise for others. Label which layer a claim rests on.

## Measurement (commit-before-measure)

Pilot it before making it permanent: in research and tool-evaluation deliverables, record independent-view counts alongside evidence grades. Set a baseline and pass criteria from the first 30 sampled claims (observation duplication rate, corroboration overcount rate). Keep it only if measured overcount falls without losing valid evidence; roll back if it only adds ceremony.
