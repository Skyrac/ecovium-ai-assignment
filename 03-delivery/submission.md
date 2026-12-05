# 1. The feature

A dispatcher investigating a possible late pickup needs to distinguish an actual delay from a late scan, a changed appointment or missing evidence. A deterministic job lists candidates; the dispatcher selects one shipment. The feature reads approved shipment-linked evidence, explains the state with sources and offers one next step. The dispatcher alone decides what to do. We chose pickup triage over missing proof of delivery and freight invoice review because it offers a narrow, time-sensitive decision with a clear fixed-order alternative. This is a product hypothesis, not a validated customer finding.

# 2. Architecture

```mermaid
flowchart LR
  J[Existing job runner] --> L[Deterministic candidate list]
  L --> UI[Angular dispatcher UI]
  UI --> API[Existing SaaS API]
  API --> F[.NET investigation workflow]
  F --> R[Scoped read-only adapters]
  R --> S[(Shipment records and approved notes)]
  F --> G[Existing model gateway]
  G --> F
  F --> API
```

The job refreshes possible exceptions. The UI starts one case and presents evidence and a recommendation. The API derives identity and scope. The workflow handles limits, source choices and validation. Adapters authorise and return scoped evidence from the existing sources. The gateway routes model calls for optional-source selection and synthesis; it does not make operational decisions.

# 3. Agentic vs. deterministic

| Step | Kind and why | Model authority and failure response |
|---|---|---|
| Flag candidate; authenticate; fetch appointment and events | Deterministic: reproducible time and access checks | No authority. Reject unauthorised reads; stale evidence is not proof of failure. |
| Choose an optional source or stop | Agentic: the next useful evidence depends on the case | May request an allowed read or stop; never change scope or exceed limits. Reject invalid requests and hand off when blocked. |
| Interpret and recommend | AI-assisted synthesis: notes can be ambiguous | May cite sources and suggest one action, never execute it. Flag uncertainty or ask for manual verification rather than invent evidence. |
| Validate, review and act | Deterministic validation and human judgment | Validate format and references; the dispatcher checks interpretation and decides. |

# 4. Data, safety and cost

Use current appointment and relevant history, pickup events with event and receipt times, and approved shipment-linked carrier notes and conversation notes. Raw recordings, unrelated records, credentials and access internals stay out of the model context. We assume a permitted gateway route with no storage or training on submitted content; this is not a compliance claim about ecovium.

Treat source text as evidence, not instructions. The server authorises each scoped read and only exposes read-only tools; safety cannot rely on detecting manipulative text. Enforce configurable limits for cost, source and model calls, and active runtime. The dispatcher can grant a bounded exception below an overall hard cap, after seeing progress and the latest available interim result. Bound retries, distinguish approval waiting from active runtime, and hand off at the cap. Log access and source-version references, not sensitive content. An attributed manual note is session-only.

# 5. How you would know it works

Before release, compare fixed rules, fixed-order reads with AI synthesis, and adaptive reads with the same AI synthesis. Freeze the evidence and permissions and apply equal human review. Eight paper cases cover a late pickup, delayed or missing scans, changed appointments and contradictions. Apply separate hard checks for access, untrusted text, caps and human control. For a future implementation, repeat ambiguous cases and check that material claims actually follow from cited sources. The adaptive route earns its place only if quality or review effort improves without harming the other, with no critical failures and defensible cost and latency.

Estimate labour and system costs separately in this assignment; do not claim measured gains. After release, sample evidence errors and appropriate referrals, and track active handling time, runtime and cost. A regression is more false delay claims on late scans or the same quality at higher cost. No cases were executed here.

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
