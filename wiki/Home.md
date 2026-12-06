# Pickup exception triage

# 1. The feature

A deterministic job flags potentially late pickups. For one selected shipment, the agent combines structured records with approved notes or existing transcripts to distinguish a real delay from a late scan, a reschedule or missing evidence. It cites sources and proposes one next step; the dispatcher decides. Today, the dispatcher may cross-check appointment, tracking and carrier updates by hand. Less searching and fewer false escalations are hypotheses.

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

**B. Activity view.** The server checks authorisation and reads primary evidence first. A reliable pickup event within the current window with no known contradiction ends the case without a model. The model can only propose `lookup(sourceKey)` or `finish(draft)`; the server supplies case identity. Both model turns and optional reads pass the same preflight. A dispatcher may approve an eligible extension below the hard cap. Denied scope, a blocked source, an invalid result or an exhausted hard cap leads to denial or handoff. Only the dispatcher acts.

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

Manual ranges are assumptions, not benchmarks; a [U.S. DOT case study](https://rosap.ntl.bts.gov/view/dot/4036/dot_4036_DS1.pdf#page=24) reported 9 minutes for similar status research. System estimates assume fast internal reads and exclude human review and external waits. Adaptive retrieval is not shown to be faster; its case is better evidence or less human rework. Sensitivity uses EUR 45/h for labour and EUR 0.02 in extra technical cost, excluding development and overhead.

# 5. How you would know it works

Compare A (rules), B (fixed-order AI) and C (adaptive AI) on frozen inputs with the same permissions, blind review rubric, and the same model and synthesis for B/C. Let B stop early under declared rules or parallelise independent reads. Repeat ambiguous cases later. None was run.

**Matched pair (E01/E02 variant, on paper).** Both cases: 09:30 deadline, no scan at 09:45, same source permissions and timestamps (carrier 09:42, transcript 09:40).

| Carrier text and transcript | B: batch both eligible reads | C: read carrier first |
|---|---|---|
| Carrier: “Driver still en route; ETA 10:00.” The transcript only corroborates. | Cite carrier, advise dispatcher follow-up; no fact to reconstruct. | Same output after one read; no transcript needed. |
| Carrier: “See the linked call for confirmation.” Driver in transcript: “Picked up at 09:25.” | Cite driver report, not a scan; suggest verifying the missing event rather than chasing a late pickup. | Follow the reference and show the same result. If the transcript is unavailable, state what is missing and hand off. |

Count any manual search or clarification, not just reads. A fixed policy with a reliable early stop may tie C.

**Other cases and decision rule.** Grade whether claims, uncertainty and next action match the evidence. Controls: late receipt, stale forecast, revised window and completed late pickup. Missing or conflicting evidence requires handoff. Require zero critical failures on scope, embedded source instructions, hard caps and unauthorised actions. On the paper suite, propose a quality win of at least one additional correct case with no loss of a B-correct case and no increase in median active review time; or equivalent grounded quality with a meaningful paired median time saving. Set time, cost and latency tolerances before any future pilot. Otherwise keep B.

**After release.** Sample routine and hard cases; track evidence errors, handoffs, review time, latency and cost. Regressions include false delays, missed handoffs or higher cost without better quality or lower effort.

# 6. Building it with a team of three

One person leads workflow and evaluation, one owns backend and safeguards, and one owns UI and integration. **Week 1:** Agree on the evidence contract and deliver a fixed-order slice from candidate list to cited result. **Week 2:** Add adaptive lookup, failure paths and guardrails. The planned demo contrasts an existing transcript that resolves a missing scan with conflicting sources that require handoff. If capacity is tight, cut sources, not safeguards. AI coding agents can draft small changes and tests against the agreed contract; another teammate reviews each diff, checks the failure paths and owns test execution and merge. No demo was built or run.

# 7. Your AI working log

**Tools and decisions.** ChatGPT helped explore features and check the brief. In Codex in Work, I chose how to isolate the value of adaptive retrieval. Sam, the Dot assistant, drafted the rubric and cost model with separate workers; I challenged the estimates and set the limits of the exercise.

**Three prompts as entered (German), with English translations:**

> Variante 2

**English:** “Option 2.” In the project chat, I chose to add fixed-order AI to distinguish better retrieval from better synthesis.

> Die Zeitannahmen wirken noch sehr optimistisch (4 Minuten pro Fall und runtime der Agents.) Recherchiere wie lange ein dispatcher in der Regel für so einen falls benötigt und wie lange ein Agent in den jeweiligen Fällen bräuchte. In welchen Fällen ist adaptiv schneller/günstiger als feste Reihenfolge usw 

**English:** “The time assumptions still seem very optimistic (4 minutes per case and agent runtime). Research how long a dispatcher would typically take on this kind of case and how long an agent would take in each scenario. In which cases is adaptive retrieval faster or cheaper than a fixed sequence, and so on?” This replaced the blanket four-minute assumption with case-specific scenarios and a conditional cost comparison.

> Die Fälle sollen nur als Test dienen, nicht aktiv ausgeführt werden. Wir treffen Annahmen wie lange ein Disponent benötigt und wie lange der Agent brauchen würde inkl. Kosten für beide Vorgänge usw.

**English:** “The cases should only serve as test specifications; do not run them. We will make assumptions about how long a dispatcher and an agent would each take, including the costs of both processes, and so on.” I rejected proposed trial runs and a measured threshold for this exercise. We kept test specifications and labelled assumptions only.

**A factual correction.** The first AI analysis said a complete prototype offered no extra benefit under the brief. I kept the corrected interpretation: the brief says extra time earns no extra credit and code is optional, not that a prototype cannot help. This submission remains a design, not an experiment.

# 8. What you left out

- No automated contact, changes to shipments or rebooking. Keep the dispatcher responsible.
- No recording or generating new transcripts, unrestricted search, or autonomous collection of missing information in v1.
- No new identity or gateway infrastructure, multi-agent orchestration, or standalone prompt-injection detector. Put access, read-only tools and limits outside the model.
- **Next: improve pickup investigations.** Use manual handoffs to identify recurring gaps and test one additional approved read-only source first. If gaps persist, pilot bounded outreach: draft one targeted request for a missing fact to an authorised person or system, with dispatcher approval initially. Consider autonomous sending only for validated, low-risk requests under explicit policy, with minimal disclosure, rate limits, audit and timeout-to-handoff. No shipment changes.
