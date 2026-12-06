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

# 3. Agentic vs. deterministic

**Use fixed reads when sources are cheap and predictable.** Parallel reads plus one model summary may win. An adaptive read is worth testing only when evidence changes where to look, such as a note referring to a different run of the same shipment. It is not required merely to interpret text.

| Step | Type | Why | Model may | Model may never | If wrong |
|---|---|---|---|---|---|
| Flag case | Rule | Compare window and events | Nothing | Change status | Refresh when records change |
| Open and read basics | Rule | Access and scope need exact checks | Nothing | Grant access or widen scope | Deny without revealing records |
| Read or stop | Agentic | A clue can change the next useful read | Choose an approved source handle or stop | Supply IDs or URLs; skip required checks | Stale or conflicting evidence blocks clearance; show gaps |
| Interpret and suggest | AI, no tools | Notes can be ambiguous | Summarise and select a permitted next step | Treat a report as proof; propose a write or contact | Show cited excerpt and its origin; route ambiguity to review |
| Validate and display | Rule | Format, scope and freshness are checkable | Nothing | Override checks or budget | Reject invalid or stale output; hand over |
| Extend or act | Human | Own the exception and decision | Nothing | Raise a hard limit; send, rebook or update | Hand over if more reads cannot be authorised |

# 4. Data, safety and cost

**Cloud vs. in-house.** Send only case facts and necessary approved text excerpts. Before a cloud call, mask names, phone numbers and plates; if masking cannot be verified or account policy forbids cloud, use an approved in-house route or hand over. Approved model routes must not retain or train on case data. Raw recordings, credentials and other accounts' records never reach any model. Transcripts are optional: use only existing excerpts approved for this purpose. No recording or transcription in V1.

**Enforce the boundary in code.** Treat notes and tool results as untrusted evidence. The server binds typed reads to the authorised shipment and account; the model sees only approved source handles. A strict result schema limits next steps; server checks reject unsupported citation IDs or stale records. External text alone cannot mark a pickup confirmed. The panel renders plain text, labels AI suggestions and shows the cited excerpt beside its origin. Audit references, not source text.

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

**Release gate.** Before release, replay labelled cases, including missing sources and malicious notes, with multiple runs after prompt or model changes. Check access, budget and citations in code; ask dispatchers to judge the conclusion. Block on any unauthorised read, action or false clearance in the release set. Keep B unless C improves grounded accuracy or active review time without worsening the other, within agreed cost and blocked-wait limits. Before rollout, compare both routes in shadow mode without showing results to dispatchers. After rollout, track audited false clearances, overrides, handovers, p95 runtime and blocked wait. On regression, disable C and use B only if it still passes the safety gate; otherwise use manual review.

# 6. Building it with a team of three

**Week 1:** Product/evaluation defines cases and the grading rubric; backend builds the fixed-read path and safeguards; frontend connects the Angular panel. Agree on the result schema, allowed reads and tests first. **Week 2:** Add adaptive reads and demonstrate a backup-run lookup versus a safe handover. Keep fewer sources rather than weakening checks.

Use coding agents for UI drafts, mock adapters and test cases. Put contracts and boundaries in AGENTS.md. Keep small pull requests tied to acceptance tests. Require CI and replay checks; a teammate reviews account isolation, data masking and budget failures before merging.

# 7. Your AI working log

I used Codex in Work for setup and initial research. I then tried OpenAI Dots for the first time to refine proposals, design, diagrams and wording. The biggest benefit was being able to keep working with my Dot from my phone while travelling. I used a Gemini review to challenge the final draft.

**Original prompts and English translations**

> Der Agent soll außerdem unstrukturierte Daten (Gesprächsnotizen, Transkripte usw.) lesen und verstehen können um auf ein Ergebnis zu kommen. Dokumentiert soll außerdem werden, dass nächste Schritte in der Entwicklung sein können dem Agent einen eigenmächtigen Handlungsspielraum zu geben (z. B. aktive Nachfrage bei Personen/Systemen etc. wo eventuell Daten fehlen usw.)

**English:** “The agent should also read and understand unstructured data (call notes, transcripts, etc.) to reach a conclusion. Document that a later version could give it some autonomy, for example to ask people or systems for missing information.” V1 reads approved notes; it cannot ask for missing data.

> Die Zeitannahmen wirken noch sehr optimistisch (4 Minuten pro Fall und runtime der Agents.) Recherchiere wie lange ein dispatcher in der Regel für so einen falls benötigt und wie lange ein Agent in den jeweiligen Fällen bräuchte. In welchen Fällen ist adaptiv schneller/günstiger als feste Reihenfolge usw

**English:** “The time estimates still seem optimistic (four minutes per case and agent runtime). Research typical dispatcher and agent times by case. When is adaptive faster or cheaper than a fixed sequence, and so on?”

**What I corrected.** Four minutes per case was too optimistic for conflicting evidence. We split estimates by case type and separated dispatcher effort from AI runtime. I asked for a separate component diagram. We also dropped a nine-minute estimate from a freight study because it covered a different workflow.

**What I declined.** The Dot proposed two trial runs to set a time threshold. I kept this a design exercise: no cases were run and the time and cost figures are assumptions.

# 8. What you left out

- **Prove value first.** Test whether the pickup idea helps enough to justify its cost. New services, agents, a global search index and other exception types can wait.
- **Keep the first test read-only.** Use approved records and existing text. New recordings or transcripts, broad search, rebooking and automatic updates add risk without testing the core idea.
- **Document now, design later.** Try one more approved source for a recurring gap, then targeted requests with dispatcher approval if needed. Revisit autonomy only if the expected benefit justifies the cost and safeguards.
