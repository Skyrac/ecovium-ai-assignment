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

See the [primary project log](../00-project/ai-working-log.md) for source context and why these prompts were selected.
