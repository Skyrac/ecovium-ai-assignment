# 2. Architecture

**A read-only investigation inside the existing platform.** These are logical components, not new services. Existing identity, tenant storage, REST API, job runner, model gateway and telemetry are reused. The sample case assumes existing approved text is available through scoped adapters.

## A. UML component view

```mermaid
flowchart TB
    subgraph Platform["Existing SaaS platform"]
        Runner["Job runner"] --> Rules["Pickup rules"] --> List["Candidate list"]
        UI["Dispatcher screen"] --> API["REST API"]
        API --> List
        API --> Run["Investigation workflow"]
        Run --> Policy["Permissions and limits"]
        Run --> Read["Read-only connections"]
        Rules --> Read
        Read --> Data["Shipment records and approved text"]
        Run --> Gateway["Model gateway"]
        Run --> Audit["Audit log"]
    end
```

**A. Component view.** The Angular UI starts one case and shows progress. The REST API binds and rechecks the user and shipment. The job runner schedules detection. Detection reads only appointment and events under a tenant-bound job identity. The candidate view holds possible exceptions. The workflow owns the run and result checks. Server policy gates every call. Read-only adapters fetch scoped evidence. The data sources supply shipment records and approved text. The model gateway returns proposals or a draft plus usage, never direct tenant access. Audit receives outcomes and safe references.

## B. UML activity view

```mermaid
flowchart TB
    S(["Dispatcher opens one case"]) --> P["Check access and read appointment and scan"]
    P -->|No access| X(["Stop. Show no records."])
    P --> Q{"Do the records settle it?"}
    Q -->|Yes| R["Prepare a result without AI"]
    Q -->|No| L["AI picks an approved source or stops"]
    L -->|Read a source| T["Server checks permission and limits, then reads"]
    T -->|New evidence| L
    L -->|Finish| V{"Can the result be supported?"}
    R --> V
    T -->|Blocked| H["Hand over: show what is known and missing"]
    V -->|No| H
    V -->|Yes| D["Show evidence and one suggested next step"]
    D --> F(["Dispatcher decides what to do"])
    H --> F
```

**B. Activity view.** The server checks authorisation and reads primary evidence first. The model can only propose `lookup(sourceKey)` or `finish(draft)`; the server supplies case identity. Both model turns and optional reads pass the same preflight. A dispatcher may approve an eligible extension below the hard cap. Denied scope, a blocked source, an invalid result or an exhausted hard cap leads to denial or handoff. Only the dispatcher acts.

## Contracts and trust boundaries

| Boundary | Proposed contract and failure behaviour |
|---|---|
| Runner → detection | A tenant-bound service identity can read only appointments and pickup events, not unstructured text. Compare the latest applicable pickup-window end plus a configurable grace period against current time. Use time-zone-aware timestamps; exclude cancelled or reliably completed pickups and refresh the view idempotently as events arrive. A candidate is not a finding of delay. |
| UI → API → workflow | The UI supplies a shipment ID to start and a run ID to check progress or approve an extension. The server derives tenant and user from trusted authentication and rechecks access at start, progress, approval and resume. Revocation means no further reads or disclosure. Operational actions remain outside the feature. |
| Workflow → policy → adapter | The workflow resolves an allowed source key to the authorised shipment. The adapter independently rechecks source and shipment scope. An evidence item contains type, source and version reference, available text or fields, and source timestamp; an unavailable result has an explicit reason. A late receipt time is not a late pickup time. |
| Workflow → model gateway | Pass only permitted case evidence and the allowed source keys. Accept either `lookup(sourceKey)` or `finish(draft)`, never model-supplied identity, recipients or free-form queries. Separate observed events, reported claims, forecasts and unresolved findings. A transcript records when a statement was made, which can differ from the claimed pickup time. |
| Workflow → result | Return a disposition, one recommendation, per-source summaries, uncertainty or conflicts, and references to the run's actual evidence. Validate the output shape and reference membership before display. A valid reference is not proof of semantic entailment; the dispatcher can inspect sources and reject the recommendation. |
| Workflow → audit | Record outcome, guardrail decisions, duration, counters and opaque references; no prompts, free text, raw transcript, credentials or sensitive payloads. Treat source text as evidence, not instructions. |

## Run lifecycle and guardrails

- **Running → awaiting approval → running, completed or manual handoff.** Use platform-managed protected run state for resumable decisions if available; otherwise end the run and hand off. Keep raw text and dispatcher-supplied notes out of durable run state and audit. A dispatcher note is attributed, timestamped and session-only.
- **Before every gateway turn or optional source read:** enforce scope, then the operation allow-list, call counters, elapsed active time and spend. Bound model input/output and reserve conservative estimated cost before invoking the gateway; reconcile actual usage when it returns. If a safe estimate is unavailable, stop. Apply the same checks to retries and do not retry an uncertain billable call blindly.
- **Soft limit versus hard ceiling:** show progress and the latest valid interim result, or say none exists, at an eligible soft limit. The authorised dispatcher approves a run-bound extension that cannot exceed the hard ceiling or change permissions. Recheck on resume; denial, expiry and hard-cap exhaustion go to handoff. Separate approval wait from active runtime. Values remain configurable, not measured.
- **Fail closed:** never retry a rejected authorisation or silently treat an unavailable source as negative evidence. Skip a nonessential failed source if enough evidence remains and record the omission. Otherwise show safe evidence available to the dispatcher and an explicit manual clarification next step.
