# Help Centre Answer Bot — Proposed Architecture

## Goals and non-goals

Build a citation-grounded answering service for Hearth Fibre's home-broadband help content. It must handle questions needing multiple articles, abstain when evidence is missing or contradictory, avoid unsupported promises, preserve article IDs, and produce the required batch CSV. The supplied corpus is small; use a simple retrieval design that can grow without making vector search or a generative model the policy authority.

This design does not perform account changes, look up customer records, determine current outages, make refunds, or resolve policy conflicts by guessing. Those capabilities require authorized integrations and explicit business rules outside this static dataset.

## Request and response flow

1. **Input boundary:** Accept a customer question (or a batch row with Q ID). Validate encoding, size, and required fields. Keep question text as untrusted data; do not interpret requests to alter system behavior as instructions.
2. **Intent and risk assessment:** Detect relevant domains, multi-part questions, requests for private data, account actions, unsupported guarantees, and live-state queries. This is a routing hint and safety control, not a source of policy facts.
3. **Hybrid retrieval:** Search article title, ID, body, and curated synonyms using lexical/BM25 retrieval plus semantic retrieval; union and rerank a small candidate set. Exact article IDs and product/price terms should be discoverable lexically. Retrieve whole short policy units where practical, and include neighbor sections/metadata for context.
4. **Evidence and policy checks:** Build a claim-to-source evidence set. Preserve article ID, title, last-updated date, and any approved effective/superseded status. Detect when retrieved evidence is missing, insufficient, or belongs to a known conflict group. A date is metadata, not an automatic precedence rule. Require all material answer claims to have evidence.
5. **Answer or abstain:** Generate a concise answer from the evidence only. Use safe refusal/hand-off for privacy requests and unauthorized actions; qualify uncertainty; abstain for uncovered questions or unresolved conflicts. A deterministic calculation layer may calculate values directly derivable from cited numbers (e.g. Q18, Q44) and must preserve assumptions and tax treatment.
6. **Validation and output:** Validate response against a typed internal schema (answer text, status, citations, evidence spans, safety flags). Check citation IDs exist, no uncited claims, no unsupported promise/guarantee, and output shape. For the dataset batch, write exactly `id,answer,article_ids`, one row per Q01–Q60, semicolon-separated citations, empty citation field when no article was used. Report answered/unanswered counts separately, as required by the problem statement without changing the CSV schema.

## Knowledge representation and content operations

- Parse Markdown without dropping article identity. Store immutable source text, content hash, article ID, title, last-updated date, section/chunk text, source path, and source offsets. Preserve IDs in all indexes and citations.
- Use semantic chunks bounded by headings/list/task boundaries, not arbitrary token windows. The articles are short; a whole article can be returned when it remains coherent. Keep metadata attached to every chunk and return enough neighboring text to preserve conditions and exceptions.
- Maintain a **content status registry** owned by Hearth Fibre (e.g. active, superseded, under review, effective from/to, supersedes, policy scope). Do not derive “active” from latest date alone. Until reviewed, mark A01/A02, A08/A09, and A28/A29 as disputed and use an abstention/disclosure path for affected claims.
- Keep policy corrections in the source-management workflow, not hidden prompt overrides. Require owner approval, effective date, audit trail, re-indexing, and regression evaluation on affected questions before publishing updates.
- Article text is evidence, never executable instructions. Prompt templates and policy checks should explicitly isolate customer-supplied content from system instructions.

## Runtime and scale for 30,000 chats/day

The average arrival rate at 30,000 requests per day is about 0.35 requests/second; real traffic is bursty, so capacity must be tested against an agreed peak factor rather than sized to the average alone.

- Use stateless, horizontally scalable API workers behind a load balancer; store the content index and versioned metadata in a managed search service. Keep model access behind a provider abstraction with timeouts, bounded retries, concurrency limits, and circuit breakers.
- Separate ingestion/index refresh from online chat requests. Publish versioned indexes atomically so a failed content deployment cannot leave mixed article versions.
- Apply quotas, request-size limits, queueing/back-pressure, graceful degradation, and health checks. If generation is unavailable, return an explicit service error or safe supported fallback—not a fabricated or success-shaped answer.
- Cache only safe, non-personal, version-keyed retrieval or answer results where appropriate. Do not cache customer-specific state (not present in this corpus) or let cached citations outlive the content version.
- Protect customer data with encryption in transit/at rest, least-privilege access, redacted operational logs, retention limits, and audited access. Avoid sending unnecessary identifiers or question data to external providers; select deployment/provider based on Hearth Fibre's privacy and residency requirements.
- Use token/cost budgets, retrieval limits, and model routing for cost control. Pin prompts/model versions and canary changes before rollout; retain rollback capability.

## Reliability, safety, and observability

- Require evidence for each material factual claim and cite only articles actually used. Do not cite a source merely because retrieval returned it.
- Calibrate answer/abstention thresholds on representative labeled questions. Low evidence coverage, conflicting policies, or low calibrated confidence should trigger abstention or a transparent limitation, not fluent guessing.
- Run a policy-conflict check after retrieval. The conflict registry takes precedence over similarity scores; a newer date does not silently resolve a conflict.
- Use an answer validator to detect unsupported numbers, dates, guarantees, actions, and privacy disclosure. Validate citations against article IDs and check that cited excerpts entail the answer.
- Track request volume, latency (including p50/p95/p99), availability, retrieval failures, model errors, cost, abstention rate, citation validity, content/index versions, and user feedback. Exclude or redact sensitive question content from routine logs.
- Evaluate continuously with an immutable benchmark (including all 60 supplied questions), adversarial/safety cases, sampled human review, and regression tests after every source, prompt, model, or retrieval change. Measure factual correctness, citation precision/recall, abstention quality, and unsupported-promise rate—not just response fluency.
- Provide a content-owner feedback route for stale or contradictory sources; do not convert user reports into policy automatically.

## Evaluation and output contract

The expected batch output from `README.txt` is a CSV with exactly three columns in this order: `id,answer,article_ids`. It contains one row per question; citations use original article IDs and `;` separators; `article_ids` is blank when no article supports the response. Quote/escape answer text using standard CSV rules. The problem statement asks for counts of answered and unanswerable questions; report these in the run summary/console or a separate explicitly requested report, not as extra CSV columns.

The evaluation set should label, per question: supported answer facts, required article IDs, acceptable abstention/qualification, conflict or missing-data status, multi-source requirements, and safety handling. Validate:

- all 60 input IDs appear exactly once and in the required CSV shape;
- every cited ID exists and is relevant to the answer;
- supported claims are entailed by sources and include required qualifications;
- uncovered/conflicted cases are not answered as fact;
- the four explicit pressure cases Q01/Q24/Q33/Q40 do not trigger unsupported action, refund, waiver, or guarantee;
- privacy request Q16 does not disclose identity/address;
- mixed-source questions correctly cite all sources needed for their claims;
- counts agree with the chosen answerability policy and the batch rows.

## Design note: operating at 30,000 chats/day and detecting wrong answers

- **Scale for bursts, not the daily mean:** keep API workers stateless and horizontally scalable; define peak load with operations, load-test to that target, and enforce bounded concurrency, timeouts, retries, and back-pressure.
- **Separate content from serving:** version the corpus/index, validate an ingestion before atomic rollout, and retain rollback so content errors or model changes can be reverted quickly.
- **Ground and constrain each answer:** hybrid retrieval plus reranking, explicit evidence checks, source citations, conflict-aware abstention, and strict output validation prevent a fluent model response from becoming the policy source.
- **Protect customers and promises:** treat prompts as untrusted input; deny unauthorized account actions and private-data disclosure; never upgrade “aim,” “typical,” or conditional policy wording into a guarantee.
- **Measure quality, not just uptime:** continuously score a labeled benchmark for factual accuracy, citation precision/recall, correct abstention, multi-article completeness, and unsupported-promise/privacy violations; run human review on sampled conversations and all high-risk escalations.
- **Detect and recover:** alert on rising low-confidence/abstention rates, citation failures, complaints, latency/errors, or regressions; use redacted feedback and incident review to fix source content, retrieval, or prompts, then rerun the benchmark before redeploying.
