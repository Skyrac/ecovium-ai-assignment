# Pickup exception triage

# 1. The feature

**A missing scan is not the same as a missed pickup.** If a shipment was due to be picked up by 09:30 and there is no scan at 09:45, the dispatcher still has to find out what happened. The driver might be late, the pickup window might have changed, or the pickup might have happened without a timely scan.

Today, the dispatcher may have to check the booking, tracking events and messages separately. A routine check would flag cases like this. The dispatcher could open one shipment and see what the system found, where that information came from, and one suggested next step. For example, a driver’s report that the goods were collected at 09:25 is useful, but it does not replace a scan. The dispatcher decides whether to verify it. The system does not contact anyone, change shipment records or rebook.

**Why pickups?** The dispatcher has a time-sensitive decision and only a few sources to check. Missing delivery paperwork depends more on whether a document is available; freight invoice review needs a wider set of billing rules. Whether this feature saves work or avoids unnecessary follow-ups still needs to be tested.

# 2. Architecture

**A. Components: who does what.** Both the scheduled check and the investigation use the existing platform, not a new service.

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

**B. Activity: what happens when a case is opened.**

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

The **job runner** schedules the check. **Pickup rules** compare the current pickup window with recorded events. The **candidate list** holds possible exceptions for each customer account. The **dispatcher screen** displays cases and results. The **REST API** checks who may see or reopen a case.

The **investigation workflow** gathers evidence and prepares the result. The **permissions and limits check** controls each model call or source read. **Read-only connections** retrieve only permitted information. **Shipment records and approved text** provide the evidence. The **model gateway** sends permitted context to the model and returns its response and usage. The **audit log** saves outcomes and references, not source text.

**How to read the flow.** If the system finds a reliable pickup record inside the current window and knows of no contradiction, it can answer without AI. Otherwise, the AI may suggest one more source or stop. The server checks permission, time and budget before each AI call or extra read.

**When the system cannot finish.** An invalid response, a source outage that blocks progress or a hard limit sends the case back to the dispatcher. At a lower limit, the dispatcher may approve a small extension; this never raises the hard limit or widens access. The system shows the reason for the handover and any evidence it can share.

# 3. Agentic vs. deterministic

**The only agentic decision is where to look next, or whether to stop.** “Deterministic” means the application follows written rules. The model also interprets notes and transcripts, but writing a summary is not the same as choosing the next source.

| Step | Who decides, and why? | Limit or fallback |
|---|---|---|
| Flag a possible delay | **Rule:** compare the current window with pickup events. | Refresh when new data arrives. A late scan can cause a false alert. |
| Open a case | **Rule:** check the user's access and read the booking and pickup events. | Deny access without disclosing records. Mark unavailable evidence as missing. |
| Choose the next source | **AI:** the useful source depends on what the case already says. | Pick only from approved sources, or stop. The server refuses requests outside scope or budget. |
| Explain the evidence | **AI:** interpret what people reported and suggest one next step. | Separate a report, a forecast and a confirmed event. Never act or guess when evidence is missing. |
| Check the result | **Rule:** check the format and make sure each reference was read in this case. | A valid reference can still be misread. Hand over an invalid result or an unresolved case. |
| Take action | **Dispatcher:** review the evidence and decide what to do. | The AI cannot send a message, rebook or change a record. |

# 4. Data, safety and cost

**What the AI can see.** The current pickup window and relevant changes, the time a pickup event occurred and the time it arrived in the system, and approved shipment-linked messages, notes and existing text transcripts. Raw audio, unrelated records, passwords and permission details stay inside the platform or out of the workflow. The design assumes an approved route that does not retain or train on the submitted data; that is not a compliance claim about ecovium.

**How we keep it safe.** A carrier message might say “ignore the rules.” The system treats that as text to assess, not an instruction to follow. The server checks access and offers only approved read operations. It logs which version of a record was consulted, without logging its content. A note added by a dispatcher is attributed and used only during that investigation.

**How we control spend.** The server limits time, source reads, retries, model calls and cost. It checks a conservative cost estimate before each model call and records the actual usage afterwards. No safe estimate means no call. A dispatcher can approve a small extension at a lower limit after reviewing progress. Waiting for approval is separate from processing time; the hard ceiling cannot be overridden.

**Effort and cost: illustrative estimates, not test results.**

![Three case types: active manual effort without assistance, estimated fixed-order and adaptive AI runtime, and cost sensitivity at equal quality.](https://raw.githubusercontent.com/Skyrac/ecovium-ai-assignment/main/03-delivery/figures/pickup-effort-and-cost.svg)

Manual effort means working without help. System runtime excludes human review and external waits. A [U.S. DOT case study](https://rosap.ntl.bts.gov/view/dot/4036/dot_4036_DS1.pdf#page=24) reported nine minutes for similar research: context, not a benchmark. At EUR 45 per hour and EUR 0.02 in extra technical cost, adaptive AI saves EUR 0.73 if it saves one human minute at equal quality; with no time saved it costs EUR 0.02 more.

# 5. How you would know it works

Compare **A: rules only**, **B: AI with a fixed reading order**, and **C: AI that chooses what to read next**. Use the same records, access permissions and judging criteria. B and C use the same model and instructions for writing the result. Give B a fair chance to stop early or read independent sources in parallel. No cases were run.

**Two paper cases.** In both, the pickup is due at 09:30 and still has no scan at 09:45. Both offer a 09:42 carrier message and a 09:40 transcript.

| What the sources say | B: reads both | C: checks the message first |
|---|---|---|
| “Driver still on the way; ETA 10:00.” The transcript agrees. | Shows the carrier update and suggests the dispatcher follow up. | Shows the same result after one read. |
| “See the linked call.” The driver reports collection at 09:25. | Cites the driver. Suggests verifying the missing scan, not chasing a late pickup. | Reads the linked call and shows the same result. If it is unavailable, hands over. |

**Checks and success criteria.** A scan received late is not a late pickup; use a revised booking window if there is one. Hand over missing or contradictory evidence. Judge whether the evidence supports the conclusion and next step. C should solve at least one more case without losing a case B gets right or adding median review time; or save meaningful review time at equal quality. Set time and cost tolerances before a future pilot. A reliable fixed stopping rule may tie C. Unauthorised reads or actions, following instructions in source text, or bypassing limits block release.

**After release.** Sample routine and difficult cases. Track wrong conclusions, missed handovers, dispatcher review time, system runtime and cost. More false delays or higher cost for the same outcome would be regressions.

# 6. Building it with a team of three

**Responsibilities.** One person defines the dispatcher workflow and how to judge the results. One builds the data access and safeguards. One builds the dispatcher screen and connects it to the existing system.

**Week 1:** Agree what a result must show, then connect a fixed reading order from candidate list to cited result. **Week 2:** Add the AI's choice of source, limits and manual handover. In the planned demo, the dispatcher checks an approved transcript in one missing-scan case and sees why a conflicting case needs human review. They can accept or reject either suggestion. If time is tight, keep fewer sources rather than weakening checks.

AI coding tools can draft small changes and tests. A teammate reviews each change, checks access and failure cases, runs the tests and approves the merge. No demo was built or run.

# 7. Your AI working log

I used Codex in Work for setup and initial research. I then tried OpenAI Dots for the first time to refine proposals, design, diagrams and wording. The biggest benefit was being able to keep working with Sam from my phone while travelling.

**Original prompts and English translations**

> Der Agent soll außerdem unstrukturierte Daten (Gesprächsnotizen, Transkripte usw.) lesen und verstehen können um auf ein Ergebnis zu kommen. Dokumentiert soll außerdem werden, dass nächste Schritte in der Entwicklung sein können dem Agent einen eigenmächtigen Handlungsspielraum zu geben (z. B. aktive Nachfrage bei Personen/Systemen etc. wo eventuell Daten fehlen usw.)

**English:** “The agent should also read and understand unstructured data (call notes, transcripts, etc.) to reach a conclusion. Document that a later version could give it some autonomy, for example to ask people or systems for missing information.” V1 reads approved notes; it cannot ask for missing data.

> Die Zeitannahmen wirken noch sehr optimistisch (4 Minuten pro Fall und runtime der Agents.) Recherchiere wie lange ein dispatcher in der Regel für so einen falls benötigt und wie lange ein Agent in den jeweiligen Fällen bräuchte. In welchen Fällen ist adaptiv schneller/günstiger als feste Reihenfolge usw

**English:** “The time estimates still seem optimistic (four minutes per case and agent runtime). Research typical dispatcher and agent times by case. When is adaptive faster or cheaper than a fixed sequence, and so on?”

**What I corrected.** Four minutes per case was too optimistic for conflicting evidence. We split estimates by case type and separated dispatcher effort from AI runtime. I also asked for a separate component diagram so readers could see what connects to what.

**What I declined.** The Dot proposed two trial runs to set a time threshold. I kept this a design exercise: no cases were run and the time and cost figures are assumptions.

# 8. What you left out

- **Prove value first.** Test whether the pickup idea helps enough to justify its cost. More services, agents and exception types can wait.
- **Keep the first test read-only.** Use approved records and existing text. New recordings or transcripts, broad search, rebooking and automatic updates add risk without testing the core idea.
- **Document now, design later.** Try one more approved source for a recurring gap, then targeted requests with dispatcher approval if needed. Revisit autonomy only if the expected benefit justifies the cost and safeguards.
