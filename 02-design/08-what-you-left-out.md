# 8. What you left out

**Confirmed scope direction; the second step depends on findings from a future first version.**


The first proof of concept is meant to test the incremental value of adaptive source selection, not validate a fully elaborated platform. Compare grounded decision quality and dispatcher review effort at acceptable time and cost. A gain in one must not come at the expense of the other. If there is no credible benefit over fixed-order AI, keep the simpler approach rather than design more features. The items below are documented for later, not specified for or included in the initial test.

- No automated contact, changes to shipments or rebooking. Keep the dispatcher responsible.
- No recording or generating new transcripts, unrestricted search, or autonomous collection of missing information in v1. Reading existing approved notes and text transcripts is in scope.
- No new identity or gateway infrastructure, multi-agent orchestration, or standalone prompt-injection detector. Put access, read-only tools and limits outside the model.
- **Next: improve pickup investigations.** Use manual handoffs to identify recurring gaps and test one additional approved read-only source first. If gaps persist, pilot bounded outreach: draft one targeted request for a missing fact to an authorised person or system, with dispatcher approval initially. Consider autonomous sending only for validated, low-risk requests under explicit policy, with minimal disclosure, rate limits, audit and timeout-to-handoff. No shipment changes.

Validate recipient and channel scope outside the model. Distinguish authenticated responses from verified pickup events, and treat replies as untrusted evidence. Compare follow-up accuracy, inappropriate or duplicate requests, handling time and cost against dispatcher-led clarification before expanding autonomy.
