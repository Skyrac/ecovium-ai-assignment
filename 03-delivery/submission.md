# 1. The feature

A dispatcher investigating a possible late pickup needs to distinguish an actual delay from a late scan, a changed appointment or missing evidence. A deterministic job lists candidates; the dispatcher selects one shipment. The feature reads approved shipment-linked evidence, explains the state with sources and offers one next step. The dispatcher alone decides what to do. This is a product hypothesis, not a validated customer finding. The expected benefit is less manual searching and fewer unnecessary escalations, not earlier pickups by itself.

We chose pickup triage over missing proof of delivery, which depends more on document availability, and freight invoice review, which would add tariff and billing-rule scope. Pickup triage offers one time-sensitive operational decision, a small source set and a credible fixed-order baseline.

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

**A. Component view** shows the existing Angular UI, API, job runner, tenant data and gateway, and how the proposed .NET feature fits into them. The pickup job updates a logical candidate view without a model call. The API binds the authenticated principal to one shipment. The workflow manages the investigation; its policy module and read-only adapters enforce permissions and limits. The gateway routes model calls but cannot reach tenant sources. Telemetry receives safe metadata and references only.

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

**B. Activity view** starts when the dispatcher selects a candidate. The server checks scope and reads the primary evidence first. The model may propose an optional read or stop; it never executes tools or grants an exception. If a normal limit is reached, the dispatcher sees progress and can approve an extension only inside the hard cap. Denied access, a hard cap, an unavailable source that blocks progress or invalid output lead to a safe refusal or manual handoff. The dispatcher owns the operational decision.

# 3. Agentic vs. deterministic

| Step | Kind and why | Model authority and failure response |
|---|---|---|
| Detect possible delay | Deterministic: compare the latest pickup window and known events | No model authority. Late data can create a false alert; show freshness and refresh the candidate. |
| Establish scope and read primary evidence | Deterministic: derive tenant and shipment from trusted context | No authority to change scope. Deny unauthorised reads; surface unavailable evidence. |
| Choose an optional source or stop | Agentic: the next useful evidence depends on the case | May request an allowed read or stop; never change scope or exceed limits. Reject invalid requests and hand off when blocked. |
| Interpret and recommend | AI-assisted synthesis: notes can be ambiguous | May cite sources and suggest one action, never execute it. Flag uncertainty or ask for manual verification rather than invent evidence. |
| Validate and show result | Deterministic: check format and evidence references | Reject invalid references or schema. A valid reference does not prove a claim. |
| Review and act | Human: own the operational decision | No model authority. The dispatcher can reject the recommendation and investigate manually. |

**What the agent adds.** If the primary event already proves an on-time pickup, neither AI variant needs optional reads. Otherwise, a carrier reply saying the driver is still en route may be enough to recommend follow-up; a reply referring to a dispatcher phone confirmation instead makes the approved call note the useful next read. The model chooses that next read or stops based on the content, not a fixed sequence. The summary alone is not the agentic step. If simple predeclared routing and stopping cover these patterns, prefer that simpler policy.

# 4. Data, safety and cost

Use current appointment and relevant history, pickup events with event and receipt times, and approved shipment-linked carrier notes and conversation notes. Raw recordings, unrelated records, credentials and access internals stay out of the model context. We assume a permitted gateway route with no storage or training on submitted content; this is not a compliance claim about ecovium.

Treat source text as evidence, not instructions. The server authorises each scoped read and only exposes read-only tools; safety cannot rely on detecting manipulative text. Enforce configurable limits for cost, source and model calls, and active runtime. The dispatcher can grant a bounded exception below an overall hard cap, after seeing progress and the latest available interim result. Bound retries, distinguish approval waiting from active runtime, and hand off at the cap. As a design assumption, admit a model call only if a conservative cost bound fits the remaining budget and reconcile actual gateway usage afterwards. If a safe bound is unavailable, stop and hand over rather than issue another call. Log access and source-version references, not sensitive content. An attributed manual note is session-only.

**Figure 2. Effort and estimated runtime by case, with cost sensitivity.**

![Three case types: active manual effort without assistance, estimated fixed-order and adaptive AI runtime, and cost sensitivity at equal quality.](figures/pickup-effort-and-cost.svg)

Manual ranges are assumptions, not benchmarks; a [U.S. DOT case study](https://rosap.ntl.bts.gov/view/dot/4036/dot_4036_DS1.pdf#page=24) reported 9 minutes for similar status research. System estimates assume fast internal reads (one adaptive lookup in the linked-note case) and exclude human review and external waits. Adaptive retrieval is faster only if it avoids more blocking time than its extra model calls add. Cost sensitivity assumes EUR 45/h for dispatch labour and EUR 0.02 in extra technical cost; it excludes development and shared overhead.

# 5. How you would know it works

**Before release.** Compare A (fixed rules), B (fixed-order AI) and C (adaptive AI) on the same frozen inputs, permissions and human review rubric. B and C use the same model and synthesis instructions. Give B sensible stopping rules and repeat ambiguous cases to check variability. The eight scenarios below are specifications; none was run.

- **Structured controls (E03, E06–E08):** A late-arriving scan is not a late pickup; a confirmed pickup overrides an old delay forecast; an authorised reschedule changes the deadline; a completed late pickup should not be chased. **Hypothesis:** rules already suffice; an optional model call adds no value.
- **Evidence in different sources (E01–E02):** A recent carrier message may establish that the driver is still en route; an approved call note may instead report an on-time pickup despite a missing scan. Cite the decisive source. **Hypothesis:** adaptive retrieval helps only if it avoids irrelevant reads or human rework that B could not avoid with its declared rules.
- **Insufficient evidence (E04–E05):** No confirmation is not proof of failure; conflicting current evidence must remain unresolved. **Hypothesis:** the workflow preserves appropriate uncertainty and hands off rather than creating false confidence.

**Adoption rule.** Grade whether claims follow from sources, the next action is appropriate and manual referrals occur when needed. Compare B and C on grounded decision quality and active review/rework. C must improve one without worsening the other, with acceptable latency and cost. Wrong-scope reads, tool actions prompted by source text, hard-cap breaches or any autonomous operational action are release blockers. If C shows no clear benefit, retain B for comparison and revisit the agentic scope.

**After release.** Have dispatchers review a mix of routine and hard cases. Track evidence errors, appropriate referrals, active handling time, system latency and cost per case. Regression examples: more false delays from late scans, fewer appropriate handoffs, or the same quality at higher cost.

# 6. Building it with a team of three

One person leads workflow and evaluation, one leads backend and safety, and one leads UI and integration. In days 1–2 agree on the case and evidence contract. First build a fixed-order end-to-end slice, then add adaptive source selection and exercise limits and failure paths. The planned two-week demo would show two synthetic cases: a grounded recommendation when evidence is clear and a manual handoff when sources conflict. This is a delivery plan only; we did not build or run the demo. If capacity is tight, reduce source breadth, not safeguards. Coding agents can draft small changes and tests; another teammate reviews each diff and the team owns test execution and merging.

# 7. Your AI working log

ChatGPT supported discovery and challenged options. Codex in Work kept the project Markdown, decisions and architecture in sync. The Dot brought the agreed evaluation back into GitHub and used separate workers to draft the case rubric and cost assumptions. Fabian made the scope and decision choices.

**Two verbatim prompts (original German):**

> Wir können noch ergänzen dass deterministisch geprüft wird, welche Sendungen verspätet sind (sollte über einfachen backend job mit date vergleich möglich sein?), sodass die Disponentin bereits eine Vorschlagsliste mit möglicherweise verspäteten Lieferungen erhält.

> Die Fälle sollen nur als Test dienen, nicht aktiv ausgeführt werden. Wir treffen Annahmen wie lange ein Disponent benötigt und wie lange der Agent brauchen würde inkl. Kosten für beide Vorgänge usw.

**Wrong output and response.** The assistant suggested two trial runs and a measured time threshold. Fabian clarified that the cases are paper specifications for this assignment. We rejected the trial runs and the measured threshold, retained the cases as future test criteria and used explicit time and cost assumptions instead. No comparative result was measured. “Deliveries” in the first prompt was subsequently corrected by Fabian to “pickups”; the quote is unchanged.

# 8. What you left out

- No automated contact, changes to shipments or rebooking. Keep the dispatcher responsible.
- No call recording/transcription, unrestricted search, or autonomous collection of missing information. Use only already available, approved shipment-linked text.
- No new identity or gateway infrastructure, multi-agent orchestration, or standalone prompt-injection detector. Put access, read-only tools and limits outside the model.
- **Second step:** improve pickup investigations before expanding to deliveries. Use dispatcher feedback and sampled manual handoffs to identify what evidence is missing. If one recurring gap warrants it, evaluate one additional authorised, shipment-linked source against the existing workflow. Preserve read-only access, the same hard caps and dispatcher ownership.
