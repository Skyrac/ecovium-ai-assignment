# 7. Your AI working log

I used Codex in Work for setup and initial research. I then tried OpenAI Dots for the first time to refine proposals, design, diagrams and wording. The biggest benefit was being able to keep working with Sam from my phone while travelling.

**Original prompts and English translations**

> Der Agent soll außerdem unstrukturierte Daten (Gesprächsnotizen, Transkripte usw.) lesen und verstehen können um auf ein Ergebnis zu kommen. Dokumentiert soll außerdem werden, dass nächste Schritte in der Entwicklung sein können dem Agent einen eigenmächtigen Handlungsspielraum zu geben (z. B. aktive Nachfrage bei Personen/Systemen etc. wo eventuell Daten fehlen usw.)

**English:** “The agent should also read and understand unstructured data (call notes, transcripts, etc.) to reach a conclusion. Document that a later version could give it some autonomy, for example to ask people or systems for missing information.” V1 reads approved notes; it cannot ask for missing data.

> Die Zeitannahmen wirken noch sehr optimistisch (4 Minuten pro Fall und runtime der Agents.) Recherchiere wie lange ein dispatcher in der Regel für so einen falls benötigt und wie lange ein Agent in den jeweiligen Fällen bräuchte. In welchen Fällen ist adaptiv schneller/günstiger als feste Reihenfolge usw

**English:** “The time estimates still seem optimistic (four minutes per case and agent runtime). Research typical dispatcher and agent times by case. When is adaptive faster or cheaper than a fixed sequence, and so on?”

**What I corrected.** Four minutes per case was too optimistic for conflicting evidence. We split estimates by case type and separated dispatcher effort from AI runtime. I also asked for a separate component diagram so readers could see what connects to what.

**What I declined.** The Dot proposed two trial runs to set a time threshold. I kept this a design exercise: no cases were run and the time and cost figures are assumptions.

See the [primary project log](../00-project/ai-working-log.md) for the workflow, prompt context and corrections.
