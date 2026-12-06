# Review preparation

**Assignment facts (PDF p. 4).** Send one English PDF or Markdown document by **8 December 2026** to the contact who sent the assignment. No exact cutoff is specified. The 60-minute online review falls **9–11 December**; first 15 minutes are the walkthrough. No actual slot or submission is verified.

## 15-minute walkthrough

| Time | Show | Point to defend |
|---|---|---|
| 0–2 min | Dispatcher and missing-scan example | A missing event is not proof of a missed pickup. |
| 2–5 min | Two views of Figure 1 | Show dependencies and trusted identities in A; then follow the shared budget preflight, non-blocking status updates, one lookup loop and the manual handoff in B. |
| 5–8 min | Compare fixed rules, fixed-order + AI, adaptive + AI | Adaptive retrieval must earn its complexity; synthesis alone is not agency. |
| 8–11 min | Conflicting evidence, hard cap and human handoff | Source text does not grant authority; no autonomous action. |
| 11–13 min | Chapter 4 assumptions, chapter 5 hypotheses | Distinguish the cost sensitivity from the planned validation of synthetic cases. Apply the adoption rule; no tests ran. |
| 13–15 min | Team, scope cuts and AI mistake | First demo is a future plan; one real example of rejected AI advice. |

## Likely questions

- **Why not rules only?** Rules handle detection and often straightforward cases well. Use B vs C to isolate adaptive source selection on ambiguous cases. Prefer simpler B when C adds no clear value and revisit the agentic feature scope before building.
- **What can be cut first?** Reduce source types and UI polish. Do not remove tenant enforcement, evidence provenance, limits or the human decision.
- **What went wrong with AI?** It proposed measured trials. Fabian narrowed the task to specifications and cost assumptions, and the draft was corrected.
- **Where is the main residual risk?** A cited source can be stale or incorrectly interpreted, and eligible notes and transcripts may contain unnecessary text. Keep review and minimisation explicit; never claim reliable attack detection.

## Before handoff

- The v1 data boundary, team plan and hypothetical demo (a backup-run lookup and a safe handoff) are confirmed. The agreed second increment improves pickup investigations before extending to deliveries. The interview walkthrough presents the design; do not imply a functioning demo exists.
- The [five-page English PDF](Ecovium-AI-Engineer-Technical-Assignment.pdf) was checked against the heading, diagram and length requirements. Recheck after further content changes.
- Keep the two original AI prompts and relevant conversations ready. Verify the recipient and review slot from the invitation; do not assume them from the document.
- Do not send until Fabian reviews the exact document and authorises the send.

## Defend the agent and its economics
- Show three paper outcomes: the routine no-model tie, a note pointing to an approved backup run, and stale reassurance that must not clear the case. Let the fixed-order baseline parallelise and use reliable stopping rules. Keep it if the adaptive arm cannot show a safe benefit.
- Separate active review, blocked waiting and system runtime. At EUR 45/h, ten extra blocked seconds cost EUR 0.125. With EUR 0.02 extra technical cost, the break-even point is about 12 seconds less active review. That is a sensitivity example; no latency or savings were measured.
- The PDF requires **at most**, not exactly, five pages plus diagrams. Prioritise arguments and evidence over padding.

**Clarifying without guessing:** An existing, approved transcript can distinguish a driver's report of a completed pickup from an ETA. V1 cites the passage and hands off if the gap remains. A later pilot might send one narrowly scoped request to an authorised person or system, first with dispatcher approval and only later autonomously within validated policy. This is a roadmap option, not part of the demo.

## Ready for follow-up questions

Explain the tenant route, typed read-only handles, validated citations and why approved transcripts are optional. For a model change, explain paired replay, the hard release gate, shadow rollout and falling back to B. See the [five-point closeout](review-follow-through.md).

**Quantitative proposal:** 50 labelled anonymised or synthetic cases plus separate safety cases, three replays, at least 98% of citations substantively supporting claims, at least 95% consistency across repeated dispositions, zero unauthorised operations or false clearances, and p95 at most two seconds to show booking and scans. Confirm before a pilot; those are not measured results or hard service caps.
