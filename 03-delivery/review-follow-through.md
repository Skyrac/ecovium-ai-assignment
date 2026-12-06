# Gemini action plan: disposition in review order

The [submission](submission.md), PDF and native Wiki are the current design. This checklist tracks what changed in response to the five priorities in the review. No implementation, deployment or test execution is implied.

## 1. Formal and credibility checks — done

- Reviewed the rendered architecture pages and extracted text for stray glyphs. Figure labels are 1A (components), 1B (activity) and 2 (effort and cost).
- The [FHWA primary source, report FHWA-JPO-12-069](https://rosap.ntl.bts.gov/view/dot/4036/dot_4036_DS1.pdf#page=24) does contain the nine-minute figure. It concerns a logistics supervisor's inbound shipment-status research, not a pickup-triage benchmark. Removed it rather than implying comparability.
- Identified the assistant as “my Dot,” preserved the two real German prompts and their English translations.

## 2. Agentic versus deterministic table — done

Chapter 3 separates flagging, opening and reading basic records, choosing a source, interpreting evidence, validation and the human decision. Each row makes the type, reason, permission, prohibition and failure handling explicit. A stale report cannot clear a case; the UI presents the evidence and its origin.

## 3. Data, safety, and cost controls — done at design level

- A tenant-approved route enforces data rules. Prefer redacted, shipment-scoped inputs; ambiguous masking or a cloud restriction means approved in-house routing or manual handover. No unapproved excerpts or raw audio. Typed reads are bound to one tenant and shipment; a strict result schema, citation checks and plain-text rendering limit what untrusted evidence can influence.
- Select and validate finite per-case soft and hard limits before a pilot: source reads, calls, retries, active runtime and cost. The case budget is enforced alongside the existing tenant budget; reserve before a call and reconcile usage when it returns. A soft-cap prompt explains the missing fact, not token accounting. The hard limit is never overridable. **No fixed production values were adopted:** Gemini's numbers are suggestions, not measurements or prior decisions.
- Label suggestions as AI-generated. Existing transcripts are optional, subject to approval for reuse. Before a live pilot, review the actual recording and reuse facts, applicable [§ 201 StGB](https://www.gesetze-im-internet.de/stgb/__201.html), any relevant employee-monitoring or works council questions under [§ 87 BetrVG](https://www.gesetze-im-internet.de/betrvg/__87.html), and the applicable transparency duties under [AI Act Article 50](https://eur-lex.europa.eu/eli/reg/2024/1689). No general compliance claim is made.

## 4. Agent rationale and latency economics — done

- Test three distinct outcomes under the same evidence, permissions and budget: a routine tie without a model; a note pointing to another permitted run of the same shipment, where adaptive reading may help; and stale reassurance, where early stopping can hurt. Parallel reads and reliable fixed rules are legitimate competitors. Keep the simpler route if adaptation has no evidenced advantage.
- Choose on-demand background processing with status polling. Pre-triaging unopened cases can spend money on work dispatch never reviews or surface stale snapshots; raw model streaming is unnecessary for V1.
- The example is a sensitivity calculation, not measured savings: EUR 0.02 in extra technical spend plus 10 blocked seconds at EUR 45/h adds EUR 0.145. About 12 seconds less active review breaks even. Measure blocked time, active review time and total elapsed system time separately.

## 5. Architecture, release evaluation, team and AI log — done at design level

- Three feature modules in existing .NET/Angular, with a visible model-routing boundary. No new framework, gateway, hosting environment or service assumed.
- Proposed golden set: dispatcher-labelled routine, revised-window, linked-record and contradictory cases; separate cases for unauthorised reads, unexpected output, source failure and cap exhaustion. Repeat non-deterministic cases for prompt/model changes; use automated contract/policy/citation checks and dispatcher grading. Before exposing results, compare B and C in shadow mode; after release, check for false clearances, overrides, handovers and blocked wait. If C shows no safe benefit or regresses, fall back to B only if it still passes the safety gate; otherwise use manual review. Case volume, repeats and tolerance values are pilot decisions, not claims about available data.
- Assign product/eval, backend/safety and frontend/integration. Use AGENTS.md to record tool contracts and forbidden zones; coding agents draft small changes, automated checks gate merges, and a teammate owns the review. Demo remains a plan.
- Documented real AI contributions and correction, a rejected trial-run proposal, and the reason for deferring automatic contact, broad search and a global index. No new results were fabricated.

See [review preparation](review-preparation.md) for the corresponding walkthrough.

## Additional feedback closeout

- The newer six-column table already covers the required dimensions. It now distinguishes poor source choice from early stopping and makes the human and server fallbacks explicit.
- Fixed parallel reads remain the default comparator for cheap, known sources. The case for adaptive reads is selective access to the relevant linked record, not faster model runtime by default. Carrier rate limits are an example of a possible constraint, not an assumed integration or measured fact.
- The gateway owns model routing, platform token budgets and model-call logs; the feature applies case scope and case limits and records evidence versions in the existing audit log.
- The 50 labelled cases and three replays are a proposed starting design. Citation accuracy means evidence actually supports the claim, not just that the ID exists. Consistency means the same supported disposition across repeats; it does not imply correctness. The two-second p95 target is for the initial useful view, not AI completion. The example numbers are hypotheses, not live settings or results.
- The team workflow separates small agent contributions from engineer-owned safety controls; contracts and acceptance tests precede changes, CI gates include replay, and a teammate reviews failure paths before merge.
