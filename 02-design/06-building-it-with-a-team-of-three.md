# 6. Building it with a team of three

**Proposed delivery plan.** Reuse the existing .NET application, Angular UI and model gateway. Give each person an area to lead and another teammate to review.

| Lead | Owns | Dependency / cross-review |
|---|---|---|
| Product and evaluation | Define the dispatcher workflow, synthetic fixtures, reviewer rubric and acceptance conditions; lead demo. | Agree the evidence/result contract with backend and review that UI messages support the intended decision. |
| Backend and safety | Build candidate detection, shipment-scoped read adapters, fixed-order reference and bounded adaptive loop. | Pair with product on hard limits and negative checks; UI lead reviews API and failure states. |
| UI and integration | Build the candidate list, investigation display, cited evidence, manual handoff and bounded approval experience. | Develop against stubs, then integrate; backend lead reviews whether the UI exposes only authorised data and valid actions. |

**Sequence.** Days 1–2: freeze one user journey, evidence contract and reference cases. Days 3–5: complete a vertical slice with the fixed-order path and dispatcher review. Week 2: add the adaptive lookup, caps, safe failure states and the selected negative checks. Defer polished administration and production rollout. If time slips, reduce source breadth, not access checks or human control.

**Two-week demo.** From a synthetic candidate list, open one shipment, use a fresh carrier note to explain why an alert matters, and let the dispatcher decide. Then show an unresolved conflict, a source outage or a reached limit leading to a clear manual handoff; show that unauthorised reads are denied. This is a future demo plan, not completed implementation or test results.

**AI coding workflow.** Use coding agents for narrow scaffolding, contracts, fixtures or test drafts against reviewed acceptance criteria. No customer data or secrets in prompts. A teammate reviews each generated diff; the team runs checks and owns the merge. For tenant scoping, budget enforcement and expiry, require independent negative tests and do not accept model review alone.
