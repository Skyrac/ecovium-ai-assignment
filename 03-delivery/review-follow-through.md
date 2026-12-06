# Review follow-through

This note records how the external AI review was evaluated. The submission is still a design exercise. The example cases, figures and release gates are proposals, not test results.

| Feedback | Applied decision |
|---|---|
| A cheap fixed read might beat adaptation. | Keep that as the default comparator. Use a same-shipment backup-run reference and a stale reassurance case to test where adaptation might win or lose. A reliable fixed routing rule is a legitimate tie or win, not a bug in the baseline. |
| Runtime can block a dispatcher. | Start only on demand. Show the booking and scans first, queue the inquiry and let the existing Angular panel poll. Media links and intermediate model output are not streamed. Report elapsed time, blocked wait and review effort separately. |
| Clarify technical boundaries. | Use existing roles, data access, gateway and audit. Bind server-side tools to one account and shipment. Check inputs and outputs; show citations and source status. Cloud receives only approved redacted context; inability to enforce that rule means in-house or handover. |
| Specify numbers and platform changes. | Keep per-case caps configurable, as decided earlier. Confirm threshold values and tenant limits before a pilot. Do not prescribe new hosting, new frameworks, measured latency or additional connectors for V1. |
| Remove or verify the nine-minute comparison. | The original is FHWA's [Electronic Freight Management Case Studies: A Summary of Results](https://rosap.ntl.bts.gov/view/dot/4036/dot_4036_DS1.pdf#page=24), report FHWA-JPO-12-069. The number refers to a known-container-number lookup in an inbound container workflow, not pickup-exception triage. Remove the comparison from the submission. |
| Run a broader evaluation and make the team process concrete. | Specify repeated release replay, hard security gates, dispatcher grading and a potential shadow run. Define shared contracts, safe delegation and human review. No test cases were executed as part of this assignment. |

The PDF, submission Markdown and native Wiki are the current proposal. Earlier design notes record how it evolved.
