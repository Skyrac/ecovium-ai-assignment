# Pickup exception triage

# 1. The feature

**A missing scan is not the same as a missed pickup.** If the pickup was due at 09:30 and no scan has arrived by 09:45, the dispatcher still has to find out what happened. The driver may be late, on a revised run, or already loaded without a scan.

A scheduled check flags possible exceptions. The dispatcher opens one case and immediately sees the booking and scan history. If those do not settle it, the system reads approved, shipment-linked evidence in the background. It shows what it found, the source and one suggested next step. A driver's message is a report, not proof of collection. The dispatcher decides; V1 cannot make contact, rebook or edit a shipment.

**Why pickups?** This is a time-sensitive decision with a narrow scope and an existing event trail. Missing delivery paperwork is often a document-presence check; invoice exceptions need a wider set of billing rules. Here the useful source can depend on what a note says.

# 2. Architecture

**Figure 1A. Components and calls.** Three feature modules inside the existing platform, not three new services.

```mermaid
flowchart TB
    subgraph Platform["Existing SaaS platform"]
        J["Existing job runner"] --> Q[".NET pickup rules and queue"]
        U["Angular case panel"] -->|"opens / polls"| API["Existing REST API and roles"]
        API --> Q
        API --> W[".NET investigation"]
        Q --> E["Existing data access"]
        W --> E
        E --> D["Shipment records and approved text (untrusted evidence)"]
        W --> A["Existing audit log"]
        W --> G["Existing model gateway"]
        G --> I["Approved in-house model"]
    end
    G -->|"Only approved, redacted data"| C["Approved cloud model"]
```

**Figure 1B. Activity.** A dispatcher can continue working while the inquiry runs.

```mermaid
flowchart TB
    S(["Open an authorised case"]) --> R["Show booking and scans immediately"]
    R --> D{"Do the records settle it?"}
    D -->|Yes| RF["Prepare a rule-based result"]
    RF --> F["Show evidence and one next step"]
    D -->|No| Q["Queue background inquiry; panel can be left"]
    Q --> L["Choose an approved read or stop"]
    L -->|Read| P["Server checks scope and budget; reads source"]
    P -->|Evidence or unavailable source| L
    L -->|Finish| V{"Current evidence supports result?"}
    P -->|Hard limit or blocking failure| H["Hand over with known facts and gaps"]
    V -->|No| H
    V -->|Yes| F
    F --> E(["Dispatcher decides"])
    H --> E
```

The existing **job runner** schedules the checks. The **.NET pickup rules and queue** flag cases per customer account. The **Angular case panel** shows records, progress and the eventual result. The existing **REST API and roles** check access on open and every status read. The **.NET investigation** reads evidence, records progress and checks results. Existing **data access** fetches only shipment-scoped records and approved text. Those **records and texts** are evidence, not instructions. The **audit log** stores outcomes and version references. The **model gateway** applies the account's route and budget and returns usage; approved **in-house** and **cloud models** process only the inputs their route allows.

Opening a case starts the investigation only when needed. The panel polls the existing API; it need not block or stream raw model output. A newer booking or scan invalidates a stale result. No pre-analysis of unopened cases.

**Platform vs. feature.** The gateway owns model routing, platform token budgets and model-call logs. The .NET workflow owns case limits and allowed source handles; it records the evidence versions behind each result in the existing audit log. Neither the gateway nor access control is rebuilt.

# 3. Agentic vs. deterministic

**Use fixed AI when a few known sources are cheap to read.** In an ambiguous case, a note may reveal which of several shipment-linked records matters. Reading them all may hit carrier rate limits or expose unnecessary data. Adaptive reads trade extra model steps for fewer irrelevant reads; they do not automatically save time.

| Step | Type | Why | Model may | Model may never | If wrong |
|---|---|---|---|---|---|
| Flag case | Rule | Compare window and events | Nothing | Change status | Refresh when records change |
| Open and read basics | Rule | Access and scope need exact checks | Nothing | Grant access or widen scope | Deny without revealing records |
| Read or stop | Agentic | A clue can change the next useful read | Choose an approved source handle or stop | Supply IDs or URLs; skip required checks | Wrong read: show gaps. Early stop: block clearance on stale or conflicting evidence |
| Interpret and suggest | AI, no tools | Notes can be ambiguous | Summarise and select a permitted next step | Treat a report as proof; propose a write or contact | Show cited excerpt and its origin; route ambiguity to review |
| Validate and display | Rule | Format, scope and freshness are checkable | Nothing | Override checks or budget | Reject invalid or stale output; hand over |
| Extend or act | Human | Own the exception and decision | Nothing | Raise a hard limit; send, rebook or update | Hand over if more reads cannot be authorised |

# 4. Data, safety and cost

**Cloud vs. in-house.** Cloud gets only approved fields and verified redacted excerpts. Necessary unredacted personal data or a cloud-restricted account stays in-house; without an approved route, hand over. Neither route retains or trains on case data. No model sees raw audio, credentials or other accounts’ records. Only approved existing transcripts may be used.

**Contain untrusted text.** Keep system instructions separate from labelled notes and tool results. The server owns the account and shipment IDs and permits only typed, read-only source handles. Validate proposals against a strict JSON schema, an allowed next-step list and current citation IDs. A report cannot confirm collection. Render evidence as plain text with its origin and label suggestions as AI-generated. Audit references, not text.

**Limit spend.** Configure hard caps on reads, model calls, retries, active runtime and cost before a pilot. Reserve budget before each call and reconcile usage afterwards. At the soft cap show the missing fact; the dispatcher may approve a specific read within hard limits. Otherwise hand over. No automatic action.

**Figure 2. Effort and cost: planning assumptions, not measurements.**

![Three case types: estimated manual effort, fixed-order and adaptive runtime, and the cost of blocking the dispatcher.](https://raw.githubusercontent.com/Skyrac/ecovium-ai-assignment/main/03-delivery/figures/pickup-effort-and-cost.svg)

At EUR 45/h, every blocked second costs EUR 0.0125. If adaptive AI adds EUR 0.02 and blocks the dispatcher for 10 extra seconds, it costs about EUR 0.15 more per case before any review savings. It must save about 12 seconds of active review to break even in that scenario. Measure blocked wait separately from background runtime and active review.

# 5. How you would know it works

Compare **A: rules only**, **B: AI with fixed reads**, and **C: AI choosing the next read**. Use the same records, access, budget, rubric and B/C summariser. B can parallelise and stop early using rules. These are paper hypotheses; no cases were run.

| Test case | Expected result | What it distinguishes |
|---|---|---|
| Booking and current scan agree | Both B and C settle it without a model | No advantage from adaptation |
| Carrier note points to the backup morning run; no scan on the original run | Check the linked backup run; use its verified scan, or hand over if unavailable | C can select the right permitted record from the note. B can tie if a rule reliably finds it; under a shared read cap it may otherwise miss the linked record or read more |
| Reassuring carrier message is older than a cancellation | No clearance; show the conflict | A premature stop is a miss, even if it is faster |

**Proposed release checks.** Start with 50 labelled, anonymised or synthetic cases plus separate safety cases. Replay three times per model or prompt change. Targets, not results: ≥98% of citations support the claim, ≥95% consistent dispositions across repeats, zero unauthorised operations or false clearances, and p95 ≤2 s to show booking and scans. Measure completion time separately.

**Decision and rollout.** Keep B unless C improves grounded accuracy or active review time without worsening the other, within agreed cost and wait limits. Compare in shadow mode before showing results. Then track acceptance, overrides, handovers, false clearances and p95 wait. On regression, disable C; use B only if safe, else manual review.

# 6. Building it with a team of three

**Week 1:** Product/evaluation defines cases and measures; backend builds the fixed-read path; frontend connects the Angular panel to the existing API. Agree on typed request/response contracts, allowed reads and acceptance tests first. **Week 2:** Add adaptive reads behind a flag. Demo the fixed and adaptive paths on the same backup-run case, then show a safe handover. Cut sources, not checks.

**AI coding workflow.** Put contracts and boundaries in AGENTS.md. Give agents one small change with acceptance tests: UI components, typed contracts, mock adapters, unit tests or evaluation fixtures. Engineers own tenant isolation, permissions, redaction and injection guards; agents cannot merge. CI blocks on unit, integration and replay failures. A teammate checks what the tests missed, especially cross-account denial, stale citations and exhausted budgets.

# 7. Your AI working log

I used Codex in Work for setup and research. I tried OpenAI Dots for the first time to refine the design and wording from my phone while travelling. Gemini challenged the draft.

**Original prompts and English translations**

> Der Agent soll außerdem unstrukturierte Daten (Gesprächsnotizen, Transkripte usw.) lesen und verstehen können um auf ein Ergebnis zu kommen. Dokumentiert soll außerdem werden, dass nächste Schritte in der Entwicklung sein können dem Agent einen eigenmächtigen Handlungsspielraum zu geben (z. B. aktive Nachfrage bei Personen/Systemen etc. wo eventuell Daten fehlen usw.)

**English:** “The agent should also read and understand unstructured data (call notes, transcripts, etc.) to reach a conclusion. Document that a later version could give it some autonomy, for example to ask people or systems for missing information.” V1 reads approved notes; it cannot ask for missing data.

> Die Zeitannahmen wirken noch sehr optimistisch (4 Minuten pro Fall und runtime der Agents.) Recherchiere wie lange ein dispatcher in der Regel für so einen falls benötigt und wie lange ein Agent in den jeweiligen Fällen bräuchte. In welchen Fällen ist adaptiv schneller/günstiger als feste Reihenfolge usw

**English:** “The time estimates still seem optimistic (four minutes per case and agent runtime). Research typical dispatcher and agent times by case. When is adaptive faster or cheaper than a fixed sequence, and so on?”

**What I corrected.** Four minutes per case was too optimistic when evidence conflicted. We split estimates by case type and separated dispatcher effort from runtime. I asked for a component diagram. We removed a nine-minute estimate from an unrelated workflow.

**What I declined.** The Dot proposed two trial runs to set a time threshold. I kept this a design exercise: no cases were run and the time and cost figures are assumptions.

# 8. What you left out

- **Prove value first.** Test whether the pickup idea helps enough to justify its cost. New services, agents, a global search index and other exception types can wait.
- **Keep the first test read-only.** Use approved records and existing text. New recordings or transcripts, broad search, rebooking and automatic updates add risk without testing the core idea.
- **Next.** Try one more approved source for recurring gaps, then targeted requests with dispatcher approval. Revisit autonomy only if the benefit justifies the cost and safeguards.
