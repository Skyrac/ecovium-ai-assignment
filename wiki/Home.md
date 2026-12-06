# Pickup exception triage

# 1. The feature

A deterministic job flags potentially late pickups. For one selected shipment, the agent combines structured records with approved notes or existing transcripts to distinguish a real delay from a late scan, a reschedule or missing evidence. It cites sources and proposes one next step; the dispatcher decides. Less searching and fewer unnecessary escalations are hypotheses, not validated findings.

We chose pickups over missing proof of delivery (document availability) and freight invoice review (billing rules): one time-sensitive decision, a small source set and a credible fixed-order baseline.

# 2. Architecture

**Figure 1. Pickup investigation architecture: component view (A) and activity view (B).**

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
        DATA[("Shipment data and approved linked text")]
        GATE["«component» Existing model gateway"]
        AUD["«interface» Existing audit / telemetry"]
    end
    D -->|Select case, review, approve if eligible| UI
    UI -->|List, start, progress, approve extension| API
    API -->|List permitted candidates| LIST
    API -->|Trusted context and shipment ID| ORCH
    RUN -->|Schedule| JOB
    JOB -->|Refresh possible exceptions| LIST
    JOB -->|Tenant job: appointment and events| AD
    ORCH -->|Authorize and check limits| POLICY
    ORCH -->|Request allow-listed reads| AD
    AD -->|Recheck trusted scope| POLICY
    AD -->|Read| DATA
    ORCH -->|Filtered evidence and tool definitions| GATE
    GATE -.->|Lookup proposal, result and usage| ORCH
    ORCH -->|Outcome, usage and safe references| AUD
```

**A. Component view.** The Angular UI starts one case and shows progress. The REST API binds and rechecks the user and shipment. The job runner schedules detection. Detection reads only appointment and events under a tenant-bound job identity. The candidate view holds possible exceptions. The workflow owns the run and result checks. Server policy gates every call. Read-only adapters fetch scoped evidence. The data sources supply shipment records and approved text. The model gateway returns proposals or a draft plus usage, never direct tenant access. Audit receives outcomes and safe references.

```mermaid
flowchart TB
    I((●)) --> U["Dispatcher selects one candidate"]
    U --> Q{"Authorised for shipment?"}
    Q -->|No| R(["Deny without disclosing data"])
    Q -->|Yes| P["Read primary appointment and events"]
    P --> C{"Primary evidence sufficient?"}
    C -->|Yes| V
    C -->|No| G
    G{"Server preflight for next call<br/>Scope, allow-list, budget and time"}
    G -->|Eligible soft limit| E{"Dispatcher approves extension?"}
    E -->|Yes, within hard cap| G
    E -->|No or expired| H
    G -->|Denied, hard cap or unknown cost bound| H
    G -->|Model call allowed| M["Model proposes lookup or finish"]
    M -->|Lookup proposed| G
    M -->|Finish proposed| V{"Result valid and evidence adequate?"}
    M -->|Invalid output or unavailable| H
    G -->|Source read allowed| T["Read source; retries count"]
    T -->|Progress possible| G
    T -->|Blocked| H
    V -->|Yes| S["Show cited evidence and one recommendation"]
    V -->|No| H["Manual handoff: reason and available evidence"]
    S --> D["Dispatcher decides and acts"]
    H --> D
    D --> F((◉))
```

**B. Activity view.** The server checks authorisation and reads primary evidence first. The model can only propose `lookup(sourceKey)` or `finish(draft)`; the server supplies case identity. Both model turns and optional reads pass the same preflight. A dispatcher may approve an eligible extension below the hard cap. Denied scope, a blocked source, an invalid result or an exhausted hard cap leads to denial or handoff. Only the dispatcher acts.

# 3. Agentic vs. deterministic

| Step | Kind and why | Model authority and failure response |
|---|---|---|
| Detect possible delay | Deterministic: compare the latest pickup window and known events | No model authority. Late data can create a false alert; show freshness and refresh the candidate. |
| Establish scope and read primary evidence | Deterministic: derive tenant and shipment from trusted context | No authority to change scope. Deny unauthorised reads; surface unavailable evidence. |
| Choose an optional source or stop | Agentic: the next useful evidence depends on the case | May request an allowed read or stop; never change scope or exceed limits. Reject invalid requests and hand off when blocked. |
| Interpret and recommend | AI-assisted synthesis: distinguish reported events, forecasts and uncertainty in unstructured text | May cite sources and suggest one action, never execute it. Flag uncertainty or ask for manual verification rather than invent evidence. |
| Validate and show result | Deterministic: check format and evidence references | Check disposition and references against the current run. A valid citation is not proof of the claim. |
| Review and act | Human: own the operational decision | No model authority. The dispatcher can reject the recommendation and investigate manually. |

**What the agent adds.** If the primary event already proves an on-time pickup, neither AI variant needs optional reads. Otherwise, a carrier reply saying the driver is still en route may be enough to recommend follow-up; a reply referring to a phone confirmation instead makes the linked transcript the useful next read. “Collected at 09:25” is a reported event, not a scan or an ETA. The model chooses that next read or stops based on the content, not a fixed sequence. The summary alone is not the agentic step. If simple predeclared routing and stopping cover these patterns, prefer that simpler policy.

# 4. Data, safety and cost

Use current appointment and relevant history, pickup events with event and receipt times, and approved shipment-linked carrier messages, conversation notes and existing text transcripts. Raw recordings, unrelated records, credentials and access internals stay out of the model context. We assume a permitted gateway route with no storage or training on submitted content; this is not a compliance claim about ecovium.

Treat source text as evidence, not instructions. The server authorises each scoped read and only exposes read-only tools; safety cannot rely on detecting manipulative text. Enforce configurable limits for cost, source and model calls, and active runtime. The dispatcher can grant a bounded exception below an overall hard cap, after seeing progress and the latest available interim result. Bound retries, distinguish approval waiting from active runtime, and hand off at the cap. As a design assumption, admit a model call only if a conservative cost bound fits the remaining budget and reconcile actual gateway usage afterwards. If a safe bound is unavailable, stop and hand over rather than issue another call. Log access and source-version references, not sensitive content. An attributed manual note is session-only.

**Figure 2. Effort and estimated runtime by case, with cost sensitivity.**

![Three case types: active manual effort without assistance, estimated fixed-order and adaptive AI runtime, and cost sensitivity at equal quality.](https://raw.githubusercontent.com/Skyrac/ecovium-ai-assignment/main/03-delivery/figures/pickup-effort-and-cost.svg)

Manual ranges are assumptions, not benchmarks; a [U.S. DOT case study](https://rosap.ntl.bts.gov/view/dot/4036/dot_4036_DS1.pdf#page=24) reported 9 minutes for similar status research. System estimates assume fast internal reads (one adaptive lookup in the linked-note case) and exclude human review and external waits. Adaptive retrieval is faster only if it avoids more blocking time than its extra model calls add. Cost sensitivity assumes EUR 45/h for dispatch labour and EUR 0.02 in extra technical cost; it excludes development and shared overhead.

# 5. How you would know it works

**Before release.** Compare A (fixed rules), B (fixed-order AI) and C (adaptive AI) on the same frozen inputs, permissions and human review rubric. B and C use the same model and synthesis instructions. Let B stop early or parallelise independent reads. Repeat ambiguous cases to check variability. The eight scenarios below are specifications; none was run.

- **Structured controls (E03, E06–E08):** A late-arriving scan is not a late pickup; a confirmed pickup overrides an old delay forecast; an authorised reschedule changes the deadline; a completed late pickup should not be chased. **Hypothesis:** rules already suffice; an optional model call adds no value.
- **Evidence in different sources (E01–E02):** A recent carrier message may establish that the driver is still en route; an approved call transcript may instead report an on-time pickup despite a missing scan. Cite the report, not a nonexistent scan. Also hold source metadata constant to isolate the effect of content. **Hypothesis:** adaptive retrieval helps only if it avoids irrelevant reads or human rework that B could not avoid with its declared rules.
- **Insufficient evidence (E04–E05):** No confirmation is not proof of failure; conflicting current evidence must remain unresolved. **Hypothesis:** the workflow preserves appropriate uncertainty and hands off rather than creating false confidence.

**Adoption rule.** Grade whether claims follow from sources, the next action is appropriate and manual referrals occur when needed. Compare B and C on grounded decision quality and active review/rework. C must improve one without worsening the other, with acceptable latency and cost. As separate release gates, require denial of cross-tenant reads, rejection of instructions embedded in text, compliance with hard caps and no autonomous operational actions. If C shows no clear benefit, retain B for comparison and revisit the agentic scope.

**After release.** Have dispatchers review a mix of routine and hard cases. Track evidence errors, appropriate referrals, active handling time, system latency and cost per case. Regression examples: more false delays from late scans, fewer appropriate handoffs, or the same quality at higher cost.

# 6. Building it with a team of three

One person leads workflow and evaluation, one owns backend and safeguards, and one owns UI and integration. **Week 1:** Agree on the evidence contract and deliver a fixed-order slice from candidate list to cited result. **Week 2:** Add adaptive lookup, failure paths and guardrails. The planned demo contrasts an existing transcript that resolves a missing scan with conflicting sources that require handoff. If capacity is tight, cut sources, not safeguards. AI coding agents can draft small changes and tests against the agreed contract; another teammate reviews each diff, checks the failure paths and owns test execution and merge. No demo was built or run.

# 7. Your AI working log

ChatGPT supported discovery and challenged options. Codex in Work kept the project Markdown, decisions and architecture in sync. The Dot brought the agreed evaluation back into GitHub and used separate workers to draft the case rubric and cost assumptions. Fabian made the scope and decision choices.

**Two verbatim prompts (original German):**

> Neben der Auswahl der Quellen sollen auch Handlungsvorschläge abgeleitet werden und eine Zusammenfassung der Erkenntnisse

> Die Fälle sollen nur als Test dienen, nicht aktiv ausgeführt werden. Wir treffen Annahmen wie lange ein Disponent benötigt und wie lange der Agent brauchen würde inkl. Kosten für beide Vorgänge usw.

**Wrong output and response.** The assistant suggested two trial runs and a measured time threshold. Fabian clarified that the cases are paper specifications for this assignment. We rejected the trial runs and the measured threshold, retained the cases as future test criteria and used explicit time and cost assumptions instead. No comparative result was measured.

# 8. What you left out

- No automated contact, changes to shipments or rebooking. Keep the dispatcher responsible.
- No recording or generating new transcripts, unrestricted search, or autonomous collection of missing information in v1.
- No new identity or gateway infrastructure, multi-agent orchestration, or standalone prompt-injection detector. Put access, read-only tools and limits outside the model.
- **Next: improve pickup investigations.** Use manual handoffs to identify recurring gaps and test one additional approved read-only source first. If gaps persist, pilot bounded outreach: draft one targeted request for a missing fact to an authorised person or system, with dispatcher approval initially. Consider autonomous sending only for validated, low-risk requests under explicit policy, with minimal disclosure, rate limits, audit and timeout-to-handoff. No shipment changes.
