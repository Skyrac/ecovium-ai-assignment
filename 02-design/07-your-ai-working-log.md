# 7. Your AI working log

**Candidate for the submission.** Source of truth: [primary log](../00-project/ai-working-log.md).

ChatGPT supported discovery and challenged options. Codex in Work kept the project Markdown, decisions and architecture in sync. The Dot brought the agreed evaluation back into GitHub and used separate workers to draft the case rubric and cost assumptions. Fabian made the scope and decision choices.

**Two verbatim prompts (original German):**

> Wir können noch ergänzen dass deterministisch geprüft wird, welche Sendungen verspätet sind (sollte über einfachen backend job mit date vergleich möglich sein?), sodass die Disponentin bereits eine Vorschlagsliste mit möglicherweise verspäteten Lieferungen erhält.

> Die Fälle sollen nur als Test dienen, nicht aktiv ausgeführt werden. Wir treffen Annahmen wie lange ein Disponent benötigt und wie lange der Agent brauchen würde inkl. Kosten für beide Vorgänge usw.

**Wrong output and response.** The assistant suggested two trial runs and a measured time threshold. Fabian clarified that the cases are paper specifications for this assignment. We rejected the trial runs and the measured threshold, retained the cases as future test criteria and used explicit time and cost assumptions instead. No comparative result was measured. “Deliveries” in the first prompt was subsequently corrected by Fabian to “pickups”; the quote is unchanged.
