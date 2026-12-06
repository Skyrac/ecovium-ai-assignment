# 2. Architecture

**Proposed design; not implemented or validated.** The platform elements marked existing are given by the assignment; the internal feature workflow, lookup contracts and data sources are proposed and their availability is an explicit assumption. All reads and model calls are on behalf of the authenticated user and selected shipment.

## A. UML component view

```mermaid
flowchart TB
    D["Dispatcher"]
    subgraph Platform["Existing SaaS platform • proposed features are in-process components"]
        UI["«component» Angular dispatcher UI"]
        API["«component» REST API"]
        RUN["«component» Existing job runner"]
        JOB["«component» Pickup candidate detection"]
        LIST["«view» Tenant-scoped candidate list"]
        ORCH["«component» .NET investigation workflow<br/>Run state · model loop · result validation"]
        POLICY["«component» Server policy<br/>Scope · allow-list · limits"]
        AD["«component» Scoped read-only adapters"]
        DATA[("Shipment data and approved linked notes")]
        GATE["«component» Existing model gateway"]
        AUD["«interface» Existing audit / telemetry"]
    end
    D -->|Select case, review, approve if eligible| UI
    UI -->|List, start, read progress or submit decision| API
    API -->|List permitted candidates| LIST
    API -->|Trusted context and shipment ID| ORCH
    RUN -->|Schedule| JOB
    JOB -->|Refresh possible exceptions| LIST
    JOB -->|Read appointment and events| AD
    ORCH -->|Authorize and check limits| POLICY
    ORCH -->|Request allow-listed reads| AD
    AD -->|Enforce source and shipment scope| POLICY
    AD -->|Read| DATA
    ORCH -->|Filtered evidence and tool definitions| GATE
    GATE -.->|Lookup proposal, result and usage| ORCH
    ORCH -->|Outcome, usage and safe references| AUD
```

## B. UML activity view

```mermaid
flowchart TB
    I((●)) --> U(["Dispatcher: select candidate"])
    U --> A["Server: derive scope and check access"]
    A --> Q{"Authorised?"}
    Q -->|No| R(["Deny without disclosing data"])
    Q -->|Yes| P["Read current appointment and events"]
    P --> C{"Primary evidence sufficient?"}
    C -->|Yes| O["Compose or validate result"]
    C -->|No| M["Within limits: request model decision"]
    M --> K{"Model output?"}
    K -->|Finish| O
    K -->|Proposed read| B{"Read permitted within active limits?"}
    K -->|Invalid output or unavailable model| H["Manual handoff: show reason and available evidence"]
    B -->|Yes| T["Read source; retries count towards limits"]
    T -->|Progress possible| M
    T -->|Blocked| H
    B -->|Scope denied or hard cap| H
    B -->|Eligible run limit| E{"Dispatcher approves bounded extension?"}
    E -->|Yes, under hard cap| B
    E -->|No or expired| H
    O --> V{"Result valid and evidence adequate?"}
    V -->|Yes| S["Show source summaries and one recommendation"]
    V -->|No| H
    S --> D["Dispatcher decides and acts"]
    H --> D
    D --> F((◉))
    R --> F
```

**Responsibilities and contracts.** The job runner schedules candidate detection; the detection component refreshes a logical candidate view from appointment and status evidence. The UI starts one case, renders progress and accepts human decisions. The API derives identity and binds it to the selected shipment. The workflow owns the run state and orchestrates the loop. Its policy module checks scope, allowed operations and the budget snapshot; the adapters repeat scope checks on every source read. The gateway returns a lookup proposal or a draft result, plus usage. Evidence adapters return the available payload with timestamps and source references, or an explicit unavailable result. Existing telemetry receives outcome, duration, usage and permitted references, not source content. These are logical components, not new services or databases.

**Candidate detection – user-requested addition, details for discussion.** Periodically compare the current time with the latest applicable pickup-window end plus an assumed grace period, excluding cancelled/completed shipments and those with a reliable pickup confirmation. Mark the result as a *possible* exception, not proven missed pickup; carry source freshness and last-check time, account for time zones, changed appointments and late events, and refresh/remove resolved entries idempotently. Both background tenant scope and user-visible authorization are enforced deterministically. Exact timing, status mapping and list implementation remain open.

**Flow and contracts.** (1) The UI submits the selected shipment ID; the server derives tenant and user from trusted authentication and verifies access. (2) Proposed deterministic reads obtain current appointment and tracking events; a missing event is not evidence of failure. (3) The agent selects authorized read-only sources adaptively; appointment history and linked carrier notes are illustrative lookup options, not a finalized source list. The proposed server ignores model-supplied tenant or shipment identifiers and checks permission and policy on each call. (4) The workflow returns only necessary, policy-permitted evidence to the gateway; the agent selects another allowed source or stops. (5) The user has specified one recommendation and a summary of each consulted source for the dispatcher's decision. Schema, source references, gaps and validation details remain proposals for discussion. The recommendation does not execute an action.

**Boundaries and failure paths.** The user wants loose configurable limits for an initial run and cost-cause investigation; values may be set before the first run and adjusted later, but none are selected now. Configuration changes apply to new runs; active investigations keep their applicable values, with approved exceptions possible within their overall ceilings. On reaching a limit, the dispatcher should be informed and may approve a bounded exception; the agent provides its provisional result, progress and a proposed new limit. If a new interim result cannot be generated, show the latest available one, or explicitly say none is available. Multiple exceptions are possible within a user-selected overall ceiling; once reached, the dispatcher takes over. The confirmed dimensions are total cost, model and source call counts and active runtime, with human approval wait considered separately. Enforcement and exception authorization remain open. The former examples of two optional reads, three model turns and a 30-second deadline are not agreed limits. The mechanism for enforcing a spend cap, gateway capabilities and how interim results become available are also open. Authorization denial, unavailable gateway, timeout and invalid output need further handling; inaccessible sources follow the approach below. Displaying conflicting or stale records with timestamps and abstaining when evidence is insufficient remain proposals. Reference checks establish provenance, **not** that a cited passage entails a claim; reviewers must inspect the evidence and semantic evaluation remains necessary. Logging and tracing must support later investigation of steps, failures and incorrect recommendations; events and data retention are not yet specified. Candidate monitoring uses the existing job runner. A resumable investigation after human approval may need persistence and asynchronous execution; whether and how to reuse existing platform capabilities remains open.

**Unavailable sources.** Continue where possible, with bounded retries. If an outage blocks further investigation, inform the dispatcher, who may continue or take over manually. The dispatcher may supply information with its origin and time; the agent identifies it as a separate source in its summary. The addition is held in the session for the current investigation, not durably stored or versioned; if unavailable it may be entered manually again. Its use is mentioned in logs without sensitive content. Its exact authorization and session implementation remain open. Retry counts and timing are not yet selected. Source calls including retries remain within applicable limits.

**Data policy and logging.** The user assumes for the scenario that a GDPR-compliant model reached through the existing gateway neither stores submitted data nor trains on them. Sensitive data may reach the model; for the first step, the server uses a fixed selection per source, while the agent selects among allowed sources adaptively. The user accepted pickup window and optional appointment history, pickup-relevant statuses with event and receipt time, and approved shipment-linked carrier messages, conversation notes and existing text transcripts with timestamp and source reference. Free texts are not restricted initially; this can include unnecessary details. Treatment of identifiers and internal-only data remain open. The user decided logs must contain no sensitive data, only references identifying which data were retrieved or evaluated. As a scenario assumption approved by the user, approved sources are already retrievable by version and the reference identifies the version used; log fields, access controls and retention remain to be designed. Treat document and tool text as untrusted content, not instructions; allowlisted tools and deterministic permissions provide the enforcement boundary, not the prompt alone.
