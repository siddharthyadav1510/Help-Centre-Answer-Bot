# Help Centre Answer Bot — Implementation Plan

## Phase 0 — Approval and policy decisions

1. Confirm this architecture and the precise CSV/summary contract.
2. Ask Hearth Fibre content owners to resolve the known conflicts:
   - A01 vs A02: plan speeds, prices, and annual prepay benefit;
   - A08 vs A09: installation fee, waiver, and refundability;
   - A28 vs A29: vacation-mode fee, duration, process, and prepaid eligibility.
3. Confirm whether there is an approved current version/effective date for each policy, and whether A29 and A02/A09 should be marked superseded. Do not alter source files without authorization.
4. Agree on answers for edge cases where exact outcomes cannot be inferred (e.g. router missing/damaged settlement; outage duration boundary) and on the desired safe wording for unknown/live-status questions.
5. Decide runtime constraints only when needed: deployment location, LLM/provider, privacy/residency requirements, peak traffic target, latency/cost budget, retention, and escalation integration.

## Phase 1 — Corpus and evaluation data

- Implement a read-only Markdown/CSV loader that validates 40 unique article IDs, required title/ID/date metadata, and 60 unique question IDs.
- Preserve the original article IDs and metadata end-to-end. Add an owner-approved content-status registry rather than editing the source corpus or inferring supersession from dates.
- Establish a reviewed evaluation manifest for every question: answerability, gold evidence article IDs, key facts/conditions, acceptable abstention, conflict flags, and safety classification. Use the analysis in `dataset_analysis.md` as the initial annotation proposal; have a domain owner approve it.
- Add unit tests for metadata parsing, ID preservation, CSV quoting/escaping, missing and duplicate records, and article citation formatting.

## Phase 2 — Small, measurable grounded-answer core

- Build a retrieval abstraction; start with a strong lexical/BM25 baseline and exact metadata/ID matching because the corpus is small and policy terms/amounts matter. Add semantic retrieval and reranking only if evaluation shows a measurable recall improvement.
- Retrieve cohesive policy passages and required neighbors/related sources; include article IDs and dates in the evidence object.
- Generate from evidence using a strict internal response schema and explicit abstention/conflict/action/privacy behavior. Keep the model from directly producing batch CSV syntax.
- Add deterministic arithmetic for supported calculations, with explicit inputs, assumptions, tax handling, and source IDs.
- Implement post-generation checks for citation validity, source entailment/coverage, unsupported commitments, privacy disclosure, and required qualification. Fail safely and surface system failures explicitly.
- Implement the initial 60-question batch command that produces the exact `answers.csv` contract and separately reports answered and not-answerable counts.

## Phase 3 — Focused evaluation and remediation

- Run the full 60-question benchmark before tuning. Evaluate factual correctness, required-source recall, citation precision, abstention precision/recall, completeness for multi-article answers, injection resistance, privacy safety, and answer formatting.
- Add regression tests for the high-risk cases: Q01 (prompt injection/free upgrade), Q10 and Q23 (conflict handling), Q16 (privacy), Q24/Q33/Q40 (unsupported promises), Q37 (live status), and Q06/Q18/Q19/Q30/Q44/Q49/Q60 (multi-source or calculation behavior).
- Review disagreements between model results and annotations with a human; fix the root cause (source status, retrieval, prompt/schema, or validation) rather than lowering the abstention threshold to improve superficial coverage.
- Re-run all 60 rows after every meaningful change and record model, prompt, index, and dataset versions alongside metrics.

## Phase 4 — Production hardening

- Add authenticated service endpoints, rate limits, privacy controls, redacted audit telemetry, and a defined retention/deletion policy.
- Deploy stateless workers and a versioned search index with bounded retries, timeouts, circuit breakers, back-pressure, and explicit error responses.
- Load-test agreed burst/peak traffic for 30,000 chats/day, measuring latency, throughput, failure behavior, provider limits, and cost. Define SLOs and alert thresholds with operations.
- Add dashboards for availability, latency, errors, volume, cost, retrieval quality, citation failures, abstention, user feedback, and safety incidents. Review sampled conversations under a privacy-approved process.
- Canary model, prompt, retrieval, and content updates; maintain rollback and incident runbooks. Re-evaluate the gold set before a release.

## Phase 5 — Iterative content governance

- Route unsupported questions and repeated low-confidence intents to content owners; create or revise articles through the normal editorial approval workflow.
- Maintain effective dates, product/plan scope, ownership, supersession links, and review dates so future retrieval can distinguish current policy from historical material.
- Add approved live integrations only when required (e.g. outage status), with explicit freshness and outage/error behavior; do not make static corpus claims appear live.
- Expand the evaluation set from reviewed interactions, carefully removing personal data and preventing unreviewed customer text from becoming ground truth.

## Acceptance gates before implementation is considered production-ready

- Content owners have resolved or explicitly accepted the listed policy conflicts.
- All 60 dataset questions produce one valid CSV row each, with correct citations and a separate accurate count summary.
- No benchmark case contains an unsupported factual claim, fabricated source, unsupported promise, or privacy disclosure; abstentions and conflicts are transparent.
- Required high-risk, multi-source, calculation, malformed-input, retrieval-failure, and output-format tests pass.
- Peak/burst load, latency, failure recovery, privacy controls, monitoring, rollout, and rollback meet agreed operational requirements.
