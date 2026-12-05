# Verbindliche Aufgabenstellung

Quelle: [Original-PDF](AI%20Engineer%20Technical%20Assignment%20-%20Fabian.pdf), geprüft am 05.12.2026; PDF-Seiten unten. Bei Abweichungen gilt das Original.

## Auftrag und Rahmen
- Ein kleines eigenes Produktfeature für einen Logistiknutzer mit mindestens einem agentischen Schritt, in dem ein Modell entscheidet, plant oder handelt. Problem, Zuschnitt, AI-Nutzung und Trade-offs zählen mehr als Politur (S. 1–2).
- Drei Personen, erste Version in wenigen Wochen; erste Demo nach zwei Wochen (S. 2–3). Beispiele sind Größenorientierung, kein Menü (S. 2).
- Maximal fünf Seiten plus Diagramme, Englisch, PDF oder Markdown, exakt acht Abschnitte in Originalreihenfolge (S. 2–3). Code optional; falls vorhanden: Repository-Link und wenige Dateien als Sketch, kein fertiges System erforderlich (S. 3).
- Empfehlung: höchstens vier Stunden inklusive AI; mehr ist erlaubt, wird nicht erwartet und bringt keinen Extra-Credit. Dies sagt nicht, dass ein Prototyp generell keinen Vorteil bringt (S. 1).
- Bestehend: Multi-Tenant-Verwaltung, Login/Rollen/Berechtigungen, tenantbezogene Daten, REST API, Web UI, Job Runner, Integrationen (vorhanden oder ergänzbar), Model Gateway mit Routing, Budgets und Audit. Diese Plattform nicht neu entwerfen (S. 1). .NET/Angular sind Plattformkontext, Mapping willkommen, nicht erforderlich (S. 3).

## Acht Originalabschnitte
1. **The feature** – Nutzer, Problem, Umfang und Nichtumfang, Auswahl gegenüber Alternativen (S. 2).
2. **Architecture** – ein Diagramm der Komponenten und Aufrufe im Plattformkontext, ein Satz je Komponente (S. 2).
3. **Agentic vs. deterministic** – Tabelle aller Schritte mit Typ, Grund, erlaubten und verbotenen Modellentscheidungen und Folgen bei Fehlern (S. 2).
4. **Data, safety and cost** – Modelldaten, was intern bleiben muss, Prompt Injection, Kosten-/Loop-Limits, menschliche Freigabe (S. 3).
5. **How you would know it works** – konkrete Tests vor/nach Release, Metriken und Regressionen (S. 3).
6. **Building it with a team of three** – Aufteilung, Reihenfolge, Zwei-Wochen-Demo, AI-Coding-Agenten und Review ihrer Ergebnisse (S. 3).
7. **Your AI working log** – verwendete Tools/Zweck, zwei oder drei tatsächlich verwendete Prompts wortgetreu, ein echter Fehler oder überkomplexer Vorschlag und Umgang damit, Ablehnung samt Grund (S. 3). Nichts erfinden; reale weitere Arbeit abwarten, wenn noch keine menschliche Ablehnung vorliegt.
8. **What you left out** – bewusst Ausgelassenes und nächster Ausbau (S. 3).

## Termine und Review
Erhalt 04.12.2026; Abgabe spätestens 08.12.2026 an den ursprünglichen Kontakt; Online-Review 09.–11.12.2026, 60 Minuten einschließlich 15 Minuten Walkthrough. Prompts und Gespräche mitbringen (S. 4). Unklarheiten als Annahmen/Entscheidungen benennen; Rückfragen vor der Frist sind ebenfalls willkommen (S. 4).
