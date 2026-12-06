# AI-Arbeitsprotokoll – Primärquelle

Nur tatsächliche Einsätze und Entscheidungen erfassen. Wortlaut unverändert; unklare Zeitpunkte, persönliche Ablehnungen und tatsächlicher Zeitverbrauch nicht erfinden. Die englische Zusammenfassung steht in [Kapitel 7](../02-design/07-your-ai-working-log.md).

## 001 – Erste Analyse (04.12.2026 laut Gesprächskontext)
- Tool: ChatGPT. Zweck: Analyse des Assignments und Ablaufplan.
- Tatsächlicher Prompt (wortgetreu):

> Das Interview lief sehr vielversprechend. Basierend auf der Aufgabe (PDF) möchte ich eine erste Analyse und einen Ablaufplan erstellen.

- AI-Beitrag: fünf Featurekandidaten, vorläufige Präferenz A/B, exemplarische begrenzte Untersuchung und 240-Minuten-Plan.
- Menschliche Entscheidung: keine Featurewahl dokumentiert.
- Nachträgliche Korrektur am 05.12.2026: Die AI schrieb, ein vollständiger Prototyp bringe laut PDF keinen zusätzlichen Vorteil. PDF S. 1 sagt stattdessen, zusätzlicher Zeitaufwand bringe keinen Extra-Credit; Code ist optional und als Sketch zu halten (S. 3). Die Aussage wurde in der Projektbasis entsprechend berichtigt. Keine menschliche Ablehnung dazu dokumentiert. Eine Bewertung wie 23/25 aus nicht validierten Schätzungen ist kein valider Nutzennachweis.

## 002 – Übergabe an Work (bisheriger Chat)
- Tool: ChatGPT. Zweck: Übergabe und Projektstruktur.
- Tatsächlicher Prompt (wortgetreu):

> Ich möchte das ganze an Work übergeben und mit dem Projekt Ecovium verbinden. Kannst du das direkt übergeben - ansonsten erstelle mir einen Prompt zur Übergabe an Work. Dieser soll auch den Ordner mit .md Dateien befüllen für die einzelnen Bereiche und separat noch für wichtige Projektinformationen, sodass Wissen etc. darin festgehalten wird und wir auf der Basis der Dateien am Ende das Dokument aufsetzen können

- AI-Beitrag: Übergabe vorgeschlagen und laut Gespräch Work-Chat erstellt; Projektzuordnung war dort nicht verifiziert. Menschliche Entscheidung: bestehendes Ecovium-Projekt und persistente Dateien gewünscht; kein Feature ausgewählt.

## 003 – Übernahme und Initialisierung (05.12.2026)
- Tool: Codex in Work; PDF-Lese- und Projektwerkzeuge. Zweck: Original prüfen und persistente Arbeitsbasis einrichten.
- Tatsächliche Nutzeranfrage (wortgetreu):

> Continuing from [Analyse und Ablaufplan](chatgpt-conversation://6b12f049-add8-83eb-a687-47f6adf01467): Übernimm das ecovium AI Engineer Technical Assignment im bestehenden Nutzerprojekt „Ecovium“ (falls der Projekt-/Ordnerkontext nicht automatisch verfügbar ist, vom Nutzer auswählen lassen; keinen konkurrierenden Projektordner anlegen). Verwende die angehängte Originaldatei /mnt/data/AI Engineer Technical Assignment - Fabian.pdf und die bisherige Chat-Analyse als Ausgangspunkt; prüfe die PDF als verbindliche Quelle. Ziel: einen persistenten Markdown-Projektordner als Single Source of Truth für die gemeinsame Ausarbeitung einrichten, initial sinnvoll befüllen und anschließend iterativ pflegen. Nicht sofort die Abgabe finalisieren oder ein Produkt implementieren. Aufgabenstellung: ecovium, 4.12.2026, Abgabe 8.12.2026, Review 9.–11.12. (60 Min, 15 Min Walkthrough); empfohlen max. 4 Stunden inkl. AI; englisches Dokument max. 5 Seiten plus Diagramme, PDF oder Markdown, exakt acht Kapitel. Bestehende Multi-Tenant SaaS Plattform, Login/RBAC, Tenant-Daten, REST API, Web UI, Job Runner, Integrationen und Model Gateway mit Routing/Budgets/Audit sind gegeben; .NET/Angular ist optionaler Mapping-Kontext. Eine eigene kleine Feature-Idee mit mindestens einem agentischen Schritt; Team 3, erste Demo nach zwei Wochen, erste Version in wenigen Wochen. Code optional, nur Sketch. Erstelle im ausgewählten Ordner README.md (Einstieg, Dateilandkarte, Status, Arbeitsregeln, nächste Schritte), 00-project/assignment.md (verbindliche Anforderungen mit PDF-Seiten), context.md (Rolle, Plattform, relevante Interviewinformationen getrennt nach Quelle, bestätigte Fakten vs. Annahmen), plan.md (240-Minuten-Budget, Status, verbleibende Zeit), knowledge-base.md (verifiziertes Wissen, Quellen/Datum, Annahmen klar markiert), decisions.md (ADR-light: Kontext, Optionen, Entscheidung/Status, Begründung, Trade-offs), assumptions-and-open-questions.md, ai-working-log.md (echte Prompts wortgetreu, Tool, Beitrag, tatsächliche menschliche Entscheidung, Fehler/Ablehnung nur wenn tatsächlich passiert), sources.md (Quellenregister), 01-discovery/product-discovery.md, feature-candidates.md, feature-selection.md, 02-design/01-the-feature.md, 02-architecture.md, 03-agentic-vs-deterministic.md, 04-data-safety-and-cost.md, 05-how-you-would-know-it-works.md, 06-building-it-with-a-team-of-three.md, 07-your-ai-working-log.md, 08-what-you-left-out.md, 03-delivery/submission.md (noch nicht final, acht Überschriften exakt), review-preparation.md. Passe Struktur bei vorhandenen Dateien an, nichts überschreiben ohne Prüfung; vermeide unnötige Redundanz (Log als Primärquelle, Kapitel als spätere Zusammenfassung). Nutze Markdown und relative Links, Architekturdiagramm bei Bedarf Mermaid. Projektwissen und Arbeitssprache können Deutsch sein, Abgabekapitel Englisch. Initialisiere Dateien mit konkreten bereits bekannten Informationen, nicht nur leeren Vorlagen; unterscheide PDF-Anforderungen, Hypothesen und Entscheidungen. Bisherige Kandidaten A Shipment Exception Triage (eng: missed pickup), B Missing Proof of Delivery Investigation, C Freight Invoice Discrepancy, D Order Fulfillment Blocker, E Shipment Document Readiness. A und B sind vorläufige AI-Favoriten, KEINE Nutzerentscheidung. Hypothese: read-only bounded investigation mit deterministischen Tool-/Tenant-/Policy-Checks, evidenzbasierter Empfehlung, menschlicher Prüfung, kein autonomes Umbuchen. Baseline gegen regelbasierte Lösung; keine unbegründeten Frameworks, Multi-Agent-Systeme, zusätzlichen Services. Zeitbudget früher vorgeschlagen: 15/30/20/45/35/25/20/30/20 Minuten für Analyse/Discovery/Auswahl/Architektur/Safety/Evaluation/Team/Dokumentation/Review (Summe 240); tatsächlichen Verbrauch nur soweit bekannt dokumentieren. Wörtlicher erster Nutzerprompt: „Das Interview lief sehr vielversprechend. Basierend auf der Aufgabe (PDF) möchte ich eine erste Analyse und einen Ablaufplan erstellen.“ Auch aktuellen Übergabeprompt bzw. Nutzeranfrage als tatsächlichen AI-Einsatz protokollieren, nichts erfinden. Wenn sinnvoll, korrigiere und vermerke echte Fehler in bisheriger AI-Analyse (z.B. die Bewertung 23/25 beruht ausschließlich auf nicht validierten Schätzungen; nicht als Evidenz übernehmen; PDF sagt nicht mehr Aufwand bringt extra credit, nicht dass Prototyp generell keinen Vorteil bringt). Nach Initialisierung zuerst Status/Dateien und nächste sinnvolle Discovery-Schritte melden; Feature noch nicht verbindlich auswählen. Bei späterer Recherche verifizierte öffentliche Quellen mit URL/Datum dokumentieren; tatsächliche ecovium-Kundendaten/Interna nicht unterstellen. Fortschritt und Entscheidungen laufend in Dateien pflegen, finale Abgabe aus diesen Dateien ableiten, exakt acht Kapitel in Originalreihenfolge und fünf Seiten plus Diagramme einhalten. Nutzer soll jederzeit aus README und Plan weiterarbeiten können.

- AI-Beitrag: Original-PDF und bisherigen Gesprächsverlauf geprüft, Anforderungen mit Seiten belegt und die vorliegenden Projektdateien initialisiert; überzogene Prototyp-Aussage korrigiert.
- Menschliche Entscheidung: Nutzer fordert diese Arbeitsweise und noch keine Featureentscheidung. Keine darüber hinausgehende Zustimmung oder Ablehnung unterstellen.

## 004 – Gezielte Discovery (05.12.2026)
- Tool: Codex in Work mit öffentlicher Websuche. Zweck: Produkt- und Quellenrecherche, Hypothesenvergleich und Vorbereitung einer späteren Auswahl.
- Tatsächlicher Prompt (wortgetreu):

> Führe die gezielte Discovery durch

- AI-Beitrag: öffentliche Anbieter- und Standardquellen geprüft; A und B mit Persona, Datenannahmen, MVP-Grenzen sowie synthetischen Fällen gegenüber einer regelbasierten Baseline beschrieben; A–E qualitativ verglichen. A als vorläufige Empfehlung vorgeschlagen, ohne empirisch belegten Vorsprung.
- Menschliche Entscheidung: Discovery beauftragt; keine Featurewahl oder Ablehnung dokumentiert. Tatsächlicher Zeitverbrauch unbekannt.

## 006 – Zusammenfassung und gemeinsame Arbeitsweise (05.12.2026)
- Tool: Codex in Work. Zweck: bisherigen Stand zusammenfassen und Arbeitsweise für die nächsten Schritte festhalten.
- Tatsächlicher Prompt (wortgetreu):

> Wie im PDF steht, können wir Annahmen als Gegeben betrachten da dies lediglich eine Probe ist.
>
> Ich möchte die bisherigen Ergebnisse als Zusammenfassung haben um eventuelle Änderungen zu besprechen.
> Für Zukünftige Arbeitsschritte will ich dass wir gemeinsam brainstormen und verschiedene Lösungsansätze und Probleme gemeinsam besprechen.

- AI-Beitrag: bisherigen Stand für die gemeinsame Diskussion aufbereitet und Arbeitsregeln ergänzt. Es wurden dadurch keine konkreten Architekturvorschläge nachträglich als bestätigt erklärt.
- Menschliche Entscheidung: Annahmen dürfen für das Szenario als gegeben gelten; künftige Lösungsansätze und Probleme gemeinsam besprechen.

## 005 – Featurewahl und Architekturentwurf (05.12.2026)
- Tool: Codex in Work mit eigenem Worker. Zweck: die Nutzerwahl festhalten und den nächsten Entwurf im bestehenden Projekt ausarbeiten.
- Tatsächlicher Prompt (wortgetreu):

> Ich möchte A nehmen. Starte für den nächsten Schritt einen eigenen Worker im Ecovium Projekt.

- Menschliche Entscheidung: Feature A gewählt und eigener Worker für den nächsten Schritt gewünscht; eine Begründung und weitere Architekturentscheidungen wurden vom Nutzer nicht genannt.
- AI-Beitrag: Featureumfang, vorläufiges Architekturdiagramm, zugelassene Lesezugriffe, Abbruchpfade und die Abgrenzung zu deterministischen Regeln dokumentiert; Annahmen und Grenzen fortgeschrieben. Tatsächlicher Zeitverbrauch unbekannt. Keine Ablehnung oder nicht stattgefundenen Test erfinden.

## 007 – Vorschlagsliste und Agentenkontext (05.12.2026)
- Tool: Codex in Work. Zweck: gemeinsame Diskussion zur deterministischen Erkennung und zum systemübergreifenden Kontext.
- Tatsächlicher Prompt (wortgetreu):

> Wir können noch ergänzen dass deterministisch geprüft wird, welche Sendungen verspätet sind (sollte über einfachen backend job mit date vergleich möglich sein?), sodass die Disponentin bereits eine Vorschlagsliste mit möglicherweise verspäteten Lieferungen erhält.
>
> Zu dem Agenten: Gibt es weitere mögliche Knackpunkte - Schnittstellenübergreifende Datenerfassung, benötigter Kontext zum "verstehen" der Ereignisse oder Aufzeichnungen (z. B. Telefonate usw.) die nicht einfach deterministisch erfasst werden können

- Menschliche Vorgabe: eine deterministisch erzeugte Vorschlagsliste ergänzen; Nutzer fragt nach systemübergreifendem Kontext und Telefonaten. Ob auch verspätete Lieferungen und welche Quellen zum MVP gehören, ist gemeinsam zu klären.
- AI-Beitrag: Job- und Listenentwurf ergänzt, Daten- und Kontextoptionen samt Grenzen für die Diskussion dokumentiert; keine tatsächliche Telefonieintegration behauptet.

## 008 – Abholungen und Gesprächsnotizen (05.12.2026)
- Tool: Codex in Work. Zweck: Präzisierung des Featureumfangs und der Agentenbegründung festhalten.
- Tatsächlicher Prompt (wortgetreu):

> Ja sorry, ich meinte Abholungen. Gesprächsnotizen und können ebenfalls aus aufgenommenen Telefonaten abgeleitet werden. Ich würde das nur entsprechend festhalten für die Begründung des Agenten, da hier unstrukturierte Daten vorliegen

- Menschliche Festlegung: Vorschlagsliste betrifft Abholungen; Gesprächsnotizen können aus aufgenommenen Telefonaten abgeleitet werden und sollen als Beispiel unstrukturierter Daten für die Agentenbegründung festgehalten werden.
- AI-Beitrag: Unterscheidung zwischen sprachlicher Interpretation und agentischer Wahl des nächsten Abrufs klargestellt; vorhandenen autorisierten Text als Szenarioannahme beschrieben, ohne eine neue Aufnahme- oder Transkriptionsintegration festzulegen.

## 009 – Zusammenfassung und Handlungsvorschläge (05.12.2026)
- Tool: Codex in Work. Zweck: gewünschten Ergebnisumfang im Featureentwurf festhalten.
- Tatsächlicher Prompt (wortgetreu):

> Neben der Auswahl der Quellen sollen auch Handlungsvorschläge abgeleitet werden und eine Zusammenfassung der Erkenntnisse

- Menschliche Festlegung: Neben Quellenauswahl soll der Agent Erkenntnisse zusammenfassen und Handlungsvorschläge ableiten.
- AI-Beitrag: Feature, Ablauf, Ergebnisformat und Entscheidungsregister ergänzt; menschliche Prüfung bleibt der bisherige Vorschlag, eine autonome Ausführung wurde nicht beschlossen.

## 010 – Prompt für den nächsten Arbeitsschritt (05.12.2026)
- Tool: Codex in Work. Zweck: einen Übergabeprompt für die gemeinsame Ausarbeitung erstellen.
- Tatsächlicher Prompt (wortgetreu):

> Erstelle einen Prompt für den nächsten Arbeitsschritt

- Menschliche Vorgabe: einen Prompt für die Fortsetzung erstellen; die zuvor vereinbarte gemeinsame Arbeitsweise gilt weiter.
- AI-Beitrag: Prompt für die gemeinsame Diskussion von Daten, Sicherheit und Kosten vorbereitet; keine neuen Gestaltungsentscheidungen als getroffen dargestellt.

## 011 – Diskussion zu Daten, Sicherheit und Kosten (05.12.2026)
- Tool: Codex in Work; Gesprächsverlauf und lokale Projektdateien. Zweck: gemeinsame Diskussion vorbereiten.
- Tatsächlicher Prompt aus dem referenzierten Gespräch (wortgetreu):

> Setze die gemeinsame Ausarbeitung des ecovium AI Engineer Technical Assignments im bestehenden Projekt `F:\Ecovium` fort.
>
> Lies zuerst `README.md`, die verbindlichen Anforderungen in `00-project/assignment.md` und die bisherigen Feature- und Architekturentwürfe unter `02-design/`. Nutze die bestehenden Markdown-Dateien als gemeinsame Wissensbasis und prüfe sie, bevor du Änderungen vornimmst.
>
> **Aktueller Stand:**
>
> - Gewählt ist die Untersuchung möglicherweise verspäteter **Abholungen**.
> - Ein deterministischer Hintergrundjob soll auffällige Abholungen erkennen und der Disponentin eine Vorschlagsliste bereitstellen.
> - Für eine ausgewählte Sendung soll ein Agent relevante, berechtigte Informationsquellen untersuchen, Erkenntnisse zusammenfassen und begründete Handlungsvorschläge ableiten.
> - Neben strukturierten Status- und Termindaten können unstrukturierte Carrier-Mitteilungen und Gesprächsnotizen relevant sein. Gesprächsnotizen können aus aufgenommenen Telefonaten abgeleitet sein. Für das Szenario dürfen wir annehmen, dass freigegebene, sendungsbezogene Textnotizen bereits vorliegen; eine neue Telefonie- oder Transkriptionsintegration müssen wir nicht entwerfen.
> - Der bisherige Vorschlag sieht vor, dass die Disponentin die Ergebnisse prüft und selbst entscheidet, ob sie eine Maßnahme umsetzt. Die konkrete Ausgestaltung ist noch gemeinsam zu besprechen.
> - Plausible Annahmen dürfen wir für das Assignment festlegen und als gegeben behandeln. Kennzeichne sie als Annahmen, ohne reale Kundendaten oder ecovium-Interna zu behaupten.
>
> **Nächster Arbeitsschritt: Daten, Sicherheit und Kosten.**
>
> Erarbeite diesen Schritt ausdrücklich **gemeinsam mit mir**. Stelle zunächst eine kompakte Diskussionsgrundlage mit möglichen Lösungsansätzen und ihren jeweiligen Vor- und Nachteilen vor. Triff noch keine wesentlichen Gestaltungsentscheidungen an meiner Stelle.
>
> Betrachte dabei insbesondere:
>
> 1. Welche Daten der Agent für die Untersuchung benötigt und welche davon das Modell sehen sollte.
> 2. Wie wir Datenzugriff, Tenant-Grenzen und die Nutzung unstrukturierter Gesprächsnotizen im Szenario annehmen und begrenzen.
> 3. Wie der Agent mit widersprüchlichen, veralteten, unvollständigen oder manipulativen Informationen umgehen soll.
> 4. Welche Grenzen für Tool-Aufrufe, Laufzeit und Kosten sinnvoll wären. Die bisher genannten Zahlen sind lediglich Beispiele und noch nicht vereinbart.
> 5. Wie Zusammenfassung und Handlungsvorschläge nachvollziehbar bleiben und wann der Agent Unsicherheit oder fehlende Evidenz ausdrücklich benennen sollte.
> 6. Welche Entscheidung beim Menschen bleibt und was bei technischen Fehlern oder ausgeschöpften Grenzen geschieht.
>
> Verwende ein oder zwei konkrete Beispielszenarien aus der Abholuntersuchung. Vergleiche dort, wo es hilft, einfache Alternativen. Nutze das bestehende Model Gateway und die vorhandene Plattform; schlage zusätzliche Dienste oder Frameworks nur vor, wenn du ihren Nutzen begründen kannst.
>
> Stelle mir anschließend die wichtigsten offenen Entscheidungen zur Diskussion. Gehe schrittweise vor, damit wir gemeinsam brainstormen können. Halte bestätigte Entscheidungen und relevante Annahmen nach unserer Diskussion in den passenden Projektdateien fest; dokumentiere tatsächliche Prompts und Entscheidungen im AI-Arbeitsprotokoll. Finalisiere noch nicht die Abgabe und implementiere kein Produkt.

- Tatsächlicher Fortsetzungsauftrag (wortgetreu):

> Continuing from [Daten Sicherheit Kosten diskutieren](chatgpt-conversation://6b13d6f9-9838-83ea-b350-30b2b8400477): Setze die gemeinsame Ausarbeitung des ecovium AI Engineer Technical Assignments im lokalen Projekt F:\Ecovium fort. Lies zuerst README.md, 00-project/assignment.md und die Feature-/Architekturentwürfe unter 02-design/ sowie relevante vorhandene Protokolle. Nutze den vollständigen Nutzerauftrag dieser Nachricht als verbindlichen Kontext: zunächst nur kompakte Diskussionsgrundlage für Daten, Sicherheit und Kosten mit Alternativen, Vor-/Nachteilen, ein bis zwei Abholbeispielen; offene Entscheidungen schrittweise mit Nutzer diskutieren, keine wesentlichen Entscheidungen vorwegnehmen, keine Implementierung oder finale Abgabe. Erst bestätigte Entscheidungen und relevante Annahmen in passenden Dateien dokumentieren und tatsächliche Prompts/Entscheidungen im AI-Arbeitsprotokoll erfassen. Bestehende Plattform und Model Gateway nutzen; keine neuen Dienste ohne begründeten Nutzen.

- AI-Beitrag: bisherigen Gesprächsverlauf und Projektunterlagen gelesen; Diskussionsgrundlage zu Daten, Sicherheitsgrenzen und Kosten vorbereitet.
- Menschliche Entscheidung: gemeinsame schrittweise Diskussion beauftragt; keine neuen Entscheidungen zu Datenfreigabe, Schutzmaßnahmen, Grenzwerten oder Autonomie getroffen.

## 012 – Daten, Zugriff, Ergebnis und Grenzen (05.12.2026)
- Tool: Codex in Work. Zweck: Nutzerentscheidungen in die gemeinsame Wissensbasis übernehmen und offene Fragen weiter diskutieren.
- Tatsächlicher Prompt (wortgetreu):

> Daten: Wir nehmen Ansatz B, sollten ejdoch in Betracht ziehen wie wir potenziell falsche/manipulierte Inhalte identifizieren können - Die Identifikation von falschen/manipulierten Inhalten ist nur angedacht, wird aber nicht final ausgearbeitet.
>
> Zugriff: Der Agent bekommt Read-Only Zugriffe und zusätzlich werden Serverseitig nur Informationen herausgegeben die zwingend für die Arbeit des Agenten notwendig sind. Der Agent soll basierend auf dem aktuellen Status selbst entscheiden welche Quellen er abfragt und nach dem Ansatz "so wenig wie möglich, so viel wie nötig" um eine möglich hohe konfidenz in seinem Ergebnis zu erhalten.
>
> Unsicherheit: Der Agent gibt nur eine Handlungsempfehlung und eine Zusammenfassung der jeweiligen abgefragten Quellen. Die Entscheidung liegt am Ende beim Disponent.
>
> Im ersten durchlauf würde ich sehr "lose" feste grenzen definieren sodass das Modell erstmal viel Spielraum hat und wir darüber in Ursachenforschung gehen können warum kosten eventuell höher ausfallen als gewollt.

- Menschliche Entscheidungen: Strukturierte und freigegebene unstrukturierte Daten als mögliche Quellen; read-only, serverseitige Minimierung und adaptive Quellenauswahl; eine Empfehlung und Zusammenfassungen der abgefragten Quellen, operative Entscheidung beim Disponenten; zunächst lockere feste Grenzen zur Kostenanalyse.
- Offen: Erkennung falscher/manipulierter Inhalte nur angedacht; konkrete Datenfelder, Konfidenz, Grenzwerte, Messgrößen und Verhalten bei Grenzen nicht beschlossen.
- AI-Beitrag: Entscheidungen in Design und Register übernommen; nächste Diskussionspunkte vorbereitet. Keine neuen Schwellenwerte oder Prüfverfahren als beschlossen eingetragen.

## 013 – AI-Tracing und Ausnahmefreigabe (05.12.2026)
- Tool: Codex in Work. Zweck: Nachvollziehbarkeit und Vorgehen bei erreichten Grenzen gemeinsam konkretisieren.
- Tatsächlicher Prompt (wortgetreu):

> Ich möchte generell ein gutes logging und tracing für die AI, damit wir Wissen was gemacht wurde, an welchen Stellen was fehlgeschlagen ist und auch prüfen können warum eventuell falsche Maßnahmen vorgeschlagen wurden (falls es vorkommt).
>
> Wenn eine Grenze erreicht wird, soll die Disponentin Bescheid bekommen und Ausnahmen freigeben können. Dabei soll der Agent aber bereits mitgeben, was sein vorläufiges Ergebnis wäre und wie weit er ist bzw. eine neue Grenze mitdefinieren damit er auch mit Ausnahme nicht unendlich weiterläuft

- Menschliche Entscheidungen: AI-Arbeitsschritte, Fehler und mögliche Ursachen falscher Vorschläge nachvollziehbar machen. Beim Erreichen einer Grenze Disposition informieren, vorläufiges Ergebnis und Fortschritt anzeigen sowie eine neue Grenze für eine freigabepflichtige Ausnahme mitdefinieren.
- Offen: konkrete Logdaten und Aufbewahrung, Grenzwerte und technische Durchsetzung, wiederholte Ausnahmen und Fall eines nicht verfügbaren Zwischenstands.
- AI-Beitrag: Entscheidungen im Entwurf und Register aufgenommen; offene Umsetzungs- und Datenschutzfragen für die Diskussion vorbereitet.

## 014 – Datenminimierung im Logging (05.12.2026)
- Tool: Codex in Work. Zweck: die Nutzerentscheidung zur Nachvollziehbarkeit dokumentieren.
- Tatsächlicher Prompt (wortgetreu):

> Beim Logging speichern wir keine Sensiblen Daten, sondern nur Verweise darauf (welche Daten wurden abgerufen/ausgewertet). Dann kann man diese gezielt abfragen/durchsuchen falls notwendig.

- Menschliche Entscheidung: Keine sensiblen Daten im Log; Verweise auf abgerufene bzw. ausgewertete Daten für gezielte spätere Abfragen oder Suche.
- AI-Beitrag: Entscheidung in Sicherheitsentwurf und Register übernommen; Verfügbarkeit und Zugriff auf den historischen Quellenstand als offene Frage festgehalten.

## 015 – Annahme zu Quellenversionen (05.12.2026)
- Tool: Codex in Work. Zweck: Annahme zur späteren Überprüfbarkeit von Quellen festlegen.
- Tatsächlicher Prompt (wortgetreu):

> Das passt

- Menschliche Entscheidung: Zustimmung zum unmittelbar zuvor vorgeschlagenen Szenario: Freigegebene Quellen sind bereits versioniert abrufbar und der Logverweis bezeichnet die verwendete Version. Dies ist eine Annahme für das Assignment, keine Aussage über die reale ecovium-Plattform.
- AI-Beitrag: angenommene Versionierbarkeit in Sicherheitsentwurf, Architektur und Entscheidungsregister übernommen; konkrete Zugriffs- und Aufbewahrungsregeln bleiben offen.

## 016 – Gesamtobergrenze für Ausnahmen (05.12.2026)
- Tool: Codex in Work. Zweck: Grenze für wiederholte Ausnahmefreigaben festlegen.
- Tatsächlicher Prompt (wortgetreu):

> Gesamtobergrenze

- Menschliche Entscheidung: Zustimmung zur unmittelbar zuvor vorgestellten Gesamtobergrenze: Mehrere Ausnahmen sind innerhalb einer festen Gesamtgrenze für die Untersuchung möglich; danach übernimmt die Disposition die weitere Klärung. Konkrete Werte und Dimensionen sind noch nicht festgelegt.
- AI-Beitrag: Entscheidung in Sicherheitsentwurf, Architektur und Register übernommen; Einzelheiten bleiben offen.

## 017 – Größen der Gesamtobergrenze (05.12.2026)
- Tool: Codex in Work. Zweck: die gemeinsam gewählten Größen der Gesamtobergrenze festhalten.
- Tatsächlicher Prompt (wortgetreu):

> Das passt

- Menschliche Entscheidung: Zustimmung zum unmittelbar zuvor vorgeschlagenen Ansatz aus Kosten der gesamten Untersuchung einschließlich Ausnahmen, Anzahl der Modell- und Quellenaufrufe und aktiver Laufzeit; Wartezeit auf eine menschliche Freigabe getrennt betrachten. Zahlenwerte und technische Durchsetzung bleiben offen.
- AI-Beitrag: Größen im Sicherheitsentwurf, in der Architektur und im Entscheidungsregister ergänzt.

## 018 – Unzureichende Evidenz (05.12.2026)
- Tool: Codex in Work. Zweck: Umgang mit fehlenden Informationen besprechen.
- Tatsächlicher Prompt (wortgetreu):

> Ich nehme an, dass der Agent die fehlenden Informationen nicht selbständig anfordern kann (im ersten Schritt), daher würde ich zu A tendieren.

- Menschliche Präferenz: Tendenz zu der unmittelbar zuvor angebotenen Option A: manuelle Klärung als eine Handlungsempfehlung und Lücken in den Quellenzusammenfassungen benennen. Nutzer nimmt für den ersten Schritt an, dass der Agent fehlende Informationen nicht selbständig anfordern kann. Kriterien für unzureichende Evidenz sind offen.
- AI-Beitrag: Präferenz und Annahme als vorläufig dokumentiert, ohne sie als abschließend zu kennzeichnen.

## 019 – Modellverarbeitung und Datenminimierung (05.12.2026)
- Tool: Codex in Work, öffentliche Websuche. Zweck: Nutzerannahme zur Modellverarbeitung dokumentieren und DSGVO-Grundsätze knapp einordnen.
- Tatsächlicher Prompt (wortgetreu):

> Ich nehme an, dass wir ein DSGVO Konformes Modell für die Verarbeitung verwenden, dass Daten weder speichert noch darauf trainiert. Daher dürfen sensible Daten an das Modell weitergegeben werden, es sollte jedoch Serverseitig darauf geachtet werden, dass nur wirklich notwendige Daten weitergegeben werden.

- Menschliche Annahme: Für das Szenario ein DSGVO-konformes Modell ohne Speicherung und Training auf den verarbeiteten Daten annehmen; notwendige sensible Daten dürfen ans Modell, serverseitig auf wirklich notwendige Daten begrenzen.
- AI-Beitrag: Annahme in Architektur und Sicherheitsentwurf übernommen; öffentliche DSGVO-Grundsätze des EDPB als Quelle ergänzt. Kein konkretes Modell oder tatsächliche ecovium-Fähigkeiten überprüft.

## 020 – Feste Datenauswahl (05.12.2026)
- Tool: Codex in Work. Zweck: serverseitige Datenminimierung für den ersten Schritt festlegen.
- Tatsächlicher Prompt (wortgetreu):

> Im ersten Schritt feste Auswahl.

- Menschliche Entscheidung: Zustimmung zum unmittelbar zuvor vorgestellten Ansatz einer festen serverseitigen Auswahl je Quelle. Die adaptive Auswahl der erlaubten Quellen durch den Agenten bleibt bestehen; konkrete Felder oder Ausschnitte sind offen.
- AI-Beitrag: Entscheidung in Sicherheitsentwurf, Architektur und Register übernommen.

## 029 - Vergleichsvarianten für die Evaluation (05.12.2026)
- Tool: Codex in Work. Zweck: Vergleichsbasis für die Evaluation gemeinsam festlegen.
- Tatsächlicher Prompt (wortgetreu):

> Variante 2

- Menschliche Entscheidung: Zustimmung zur unmittelbar zuvor vorgestellten Variante mit drei Vergleichsarmen: feste Regeln mit fester Reihenfolge, feste Reihenfolge mit KI-Auswertung und adaptiver Agent. Gleiche synthetische Fälle, Berechtigungsumfang und menschliche Prüfung.
- AI-Beitrag: Vergleichsentscheidung im Evaluationsentwurf und Entscheidungsregister dokumentiert. Fallumfang und Bewertungsmaßstäbe bleiben offen; es wurden keine Ergebnisse gemessen.

## 025 – Quellenausfall und manuelle Ergänzung (05.12.2026)
- Tool: Codex in Work. Zweck: Verhalten bei nicht erreichbarer Datenquelle besprechen.
- Tatsächlicher Prompt (wortgetreu):

> Weiteruntersuchung mit geplanten Retry-Mechanismus ohne in Endlosaufrufe auszuufern. Sollte der Ausfall weitere Untersuchungen blockieren soll das an die Disponentin weitergegeben werden. Die Untersuchung kann dann fortgesetzt werden oder manuell übernommen (das man z. B. die Informationen aus der Quelle manuell an den Agenten übergibt)

- Menschliche Entscheidung: Bei Quellenausfall weiter untersuchen und Wiederholungen begrenzen; bei blockierendem Ausfall Disposition informieren und Fortsetzung oder manuelle Übernahme ermöglichen. Manuelle Übergabe von Quellinformationen an den Agenten als Beispiel.
- AI-Beitrag: Entscheidung in Architektur, Sicherheitsentwurf und Register aufgenommen; konkrete Wiederholungsregeln und Umgang mit manuell übergebenen Informationen bleiben offen.

## 026 – Temporäre manuelle Ergänzung (05.12.2026)
- Tool: Codex in Work. Zweck: Umgang mit von der Disposition ergänzten Informationen klären.
- Tatsächlicher Prompt (wortgetreu):

> Ja, die manuelle Ergänzung wird nicht versioniert und nicht gespeichert. Sie dient nur der aktuellen Untersuchung vom Agent und wird in den Logs erwähnt.

- Menschliche Entscheidung: Zustimmung zum unmittelbar zuvor vorgestellten Vorgehen mit Herkunft und Zeitpunkt sowie Kennzeichnung als eigene Informationsquelle. Die Ergänzung wird nicht gespeichert und nicht versioniert, dient nur der aktuellen Untersuchung und ihre Verwendung wird im Log erwähnt. Die bestehende Entscheidung, keine sensiblen Inhalte im Log zu speichern, gilt weiter.
- AI-Beitrag: temporäre Behandlung und ihre Grenze für spätere Nachvollziehbarkeit in Entwurf und Register übernommen; Wiederherstellung verlorenen Kontexts bleibt offen.

## 027 – Session für manuelle Ergänzungen (05.12.2026)
- Tool: Codex in Work. Zweck: Verfügbarkeit manuell ergänzter Informationen klären.
- Tatsächlicher Prompt (wortgetreu):

> Die Daten sollen in der Session festgehalten werden, sollten sie trotzdem nicht mehr verfügbar sein kann erneut eine manuelle Eingabe erfolgen

- Menschliche Entscheidung: Manuell ergänzte Daten werden für die aktuelle Untersuchung in der Session vorgehalten; sind sie trotzdem nicht verfügbar, kann die Disposition sie erneut eingeben. Die zuvor festgelegte fehlende dauerhafte Speicherung und Versionierung sowie inhaltsfreie Log-Erwähnung gelten weiter.
- AI-Beitrag: Entscheidung in Sicherheitsentwurf, Architektur und Register ergänzt; technische Session-Umsetzung bleibt offen.

## 028 – Nächste Schritte anhand des PDFs (05.12.2026)
- Tool: Codex in Work; Original-PDF und Projektdateien. Zweck: verbleibende Schritte für das Assignment einordnen.
- Tatsächlicher Prompt (wortgetreu):

> Was sind die nächsten Schritte für das Assignment (pdf im ordner) ?

- AI-Beitrag: Originalaufgabe und Stand der Arbeitsdateien geprüft, nächste Schritte priorisiert sowie README und Plan aktualisiert. Keine neuen fachlichen Entscheidungen getroffen.

## 021 – Quellenauswahl und Freitexte (05.12.2026)
- Tool: Codex in Work. Zweck: Datenumfang für den ersten Schritt besprechen.
- Tatsächlicher Prompt (wortgetreu):

> Wir grenzen Freitexte erstmal nicht ein. Der rest passt

- Menschliche Entscheidung: Freitexte zunächst nicht eingrenzen; Zustimmung zur unmittelbar zuvor vorgestellten Auswahl: aktuelles Abholfenster und gegebenenfalls frühere Terminänderungen, abholrelevanter Status mit Ereignis- und Empfangszeit sowie freigegebener sendungsbezogener Text mit Zeitpunkt und Quellenverweis.
- AI-Beitrag: Auswahl und Verzicht auf Freitextbegrenzung in Architektur und Sicherheitsentwurf übernommen; mögliche unnötige Angaben im vollständigen Text als Trade-off festgehalten.

## 022 – Kein neuer Zwischenstand verfügbar (05.12.2026)
- Tool: Codex in Work. Zweck: Verhalten bei nicht erzeugbarem Zwischenstand klären.
- Tatsächlicher Prompt (wortgetreu):

> Ja

- Menschliche Entscheidung: Zustimmung zum unmittelbar zuvor vorgestellten Vorgehen: Ist bei einer erreichten Grenze wegen Ausfall oder fehlendem Budget kein neuer Zwischenstand erzeugbar, erhält die Disposition den zuletzt verfügbaren Zwischenstand oder einen ausdrücklichen Hinweis, dass keiner vorliegt.
- AI-Beitrag: Entscheidung in Sicherheitsentwurf, Architektur und Register übernommen; technische Verfügbarkeit bleibt offen.

## 023 – Konfigurierbare Grenzwerte (05.12.2026)
- Tool: Codex in Work. Zweck: Festlegung der Grenzwerte besprechen.
- Tatsächlicher Prompt (wortgetreu):

> Ich möchte noch keine festen Werte hinterlegen, sondern diese über Konfiguration dynamisch vor dem ersten Lauf festgelegt werden können (bzw. auch danach)

- Menschliche Entscheidung: Keine konkreten Grenzwerte jetzt festlegen; diese sollen vor dem ersten Lauf und auch später über Konfiguration festgelegt beziehungsweise angepasst werden können. Ob Änderungen auf bereits laufende Untersuchungen wirken, ist noch offen.
- AI-Beitrag: Konfigurierbarkeit in Sicherheitsentwurf, Architektur und Entscheidungsregister ergänzt; konkrete Werte nicht erfunden.

## 024 – Gültigkeit von Konfigurationsänderungen (05.12.2026)
- Tool: Codex in Work. Zweck: Anwendung geänderter Grenzwerte klären.
- Tatsächlicher Prompt (wortgetreu):

> Die Änderung tritt erst bei einem neuen Durchlauf in Kraft

- Menschliche Entscheidung: Änderungen der Grenzwertkonfiguration gelten erst bei einem neuen Durchlauf; laufende Untersuchungen behalten ihre bisherigen Werte. Freigegebene Ausnahmen sind weiterhin innerhalb der für den Lauf geltenden Gesamtobergrenze möglich.
- AI-Beitrag: Entscheidung in Sicherheitsentwurf, Architektur und Register übernommen.

## 030 – GitHub- und Dot-Zugriff (05.12.2026)
- Tool: Codex in Work; lokale Git- und GitHub-Werkzeuge. Zweck: Veröffentlichung des Projektstands und Einrichtung von Sam-Zugriff.
- Tatsächlicher Prompt (wortgetreu):

> Kannst du die Daten in ein öffentliches Git Repo stellen und meinem Dot (Sam) Schreibenden Zugriff auf das Repository erteilen?
>
> Zusätzlich wäre es gut wenn wir dem Dot (Sam) Zugriff auf Codex und den Ecovium Projektordner geben und alles entsprechend konfigurieren

- Menschlicher Auftrag: öffentliches Repository sowie schreibenden Zugriff für Sam und Zugriff auf Codex und den Projektordner einrichten.
- AI-Beitrag: Veröffentlichungsumfang und bestehende Zugänge geprüft; der Einrichtungsstatus muss anhand tatsächlich verifizierter Ergebnisse angegeben werden.

## 031 – GitHub-Verbindung und lokaler Codex-Test (05.12.2026)
- Tool: Codex in Work; GitHub-Verbindung und lokale Codex-Konfiguration. Zweck: die angefragte Zusammenarbeit über GitHub und den Firmen-PC einrichten und prüfen.
- Tatsächliche Nutzerantwort (wortgetreu):

> Er hat bisher noch keine Verbindung, diese musst du für ihn einrichten basierend auf der bestehenden Verbindung (Skyrac)

- Menschliche Vorgabe: Sam soll die bestehende GitHub-Verbindung des Kontos Skyrac nutzen.
- AI-Beitrag: Öffentliches Repository `Skyrac/ecovium-ai-assignment` erstellt und Projektstand hochgeladen. Die bestehende GitHub-App-Verbindung zu Skyrac umfasst das Repository; ein Schreibtest über die verbundene GitHub-App mit anschließend entferntem Testbranch war erfolgreich. Der Firmen-PC war für Sam bereits als zugelassen markiert. Eine auf den Projektordner begrenzte lokale Codex-Konfiguration wurde ergänzt; lokaler Lese-/Schreibtest über einen separaten Codex-App-Server war erfolgreich. Ein tatsächlicher Zugriff durch Sam sowie die Behebung des früheren Fehlers sind damit noch nicht bestätigt.

## 032 – Evaluationsumfang, Bewertungsmaßstab und Papiervergleich (05.12.2026)
- Tool: ChatGPT/Dot (Sam). Zweck: gemeinsam Evaluationsumfang und Entscheidungsregel abgrenzen und die bestätigten Ergebnisse in die Projektdateien übernehmen. Zwei Worker erarbeiteten getrennt eine Testfallmatrix samt Bewertung sowie das Zeit- und Kostenmodell.
- Tatsächliche Nutzeranweisung (wortgetreu):

> Die Fälle sollen nur als Test dienen, nicht aktiv ausgeführt werden. Wir treffen Annahmen wie lange ein Disponent benötigt und wie lange der Agent brauchen würde inkl. Kosten für beide Vorgänge usw.

- Was nicht passte und korrigiert wurde: Die Assistenz schlug zwei Probeläufe und eine Zeitschwelle vor. Der Nutzer stellte klar, dass die Fälle für das Assignment nicht aktiv ausgeführt werden. Die Überarbeitung entfernte Probeläufe und gemessene Schwellen aus dem Umfang der Abgabe, führte die Fälle als Spezifikationen und machte das Kostenbeispiel ausdrücklich hypothetisch.
- Menschliche Entscheidung: acht Fachfälle plus separate Schutztests; Vorteil bei einem der beiden Maßstäbe Qualität und Prüfaufwand ohne Nachteil beim anderen. Es wurden weder Tests durchgeführt noch Werte gemessen.

## 033 – Abgabeentwurf und Review-Plan (05.12.2026)
- Nutzerauftrag: „Lese den Arbeitsauftrag aus der pdf (Assignment). Und leite alle weiteren Schritte ein“
- Tool: ChatGPT/Dot (Sam). Original-PDF gegen den Projektstand abgeglichen, die offenen Kapitel als Vorschläge ausgearbeitet, zwei tatsächliche Prompts für Kapitel 7 abgeglichen sowie Abgabeentwurf und Review-Plan erstellt.
- Keine neue fachliche Entscheidung als bestätigt dokumentiert, keine Tests ausgeführt und nichts eingereicht. Seitenumfang und Diagrammexport bleiben zu prüfen.

## 034 – Sicherheitsgrenze für Version 1 bestätigt (05.12.2026)
- Tool: ChatGPT/Dot (Sam). Zweck: Vorschlag zur Abgrenzung von Modellkontext und serverseitiger Durchsetzung abstimmen.
- Menschliche Entscheidung: „Ja, so übernehmen“ zur freigegebenen, sendungsbezogenen Textnutzung, zum Ausschluss von Rohaufnahmen, Zugangsdaten und fremden Datensätzen sowie zur serverseitigen Durchsetzung von Berechtigungen und Limits unabhängig von Manipulationserkennung.
- Die technische Ausgestaltung bleibt offen; keine Implementierung, Prüfung oder Messung behauptet.

## 035 – Theoretischer Team- und Demoplan bestätigt (05.12.2026)
- Tool: ChatGPT/Dot (Sam). Zweck: Arbeitsteilung, Reihenfolge und zwei Szenarien für eine hypothetische Zwei-Wochen-Demo zur Entscheidung stellen.
- Menschliche Entscheidung: Team und Demo übernommen; ausdrücklich nur theoretische Planung, keine Umsetzung. Die Abgabe trennt den geplanten Demo-Inhalt von einer tatsächlich durchgeführten Demo.

## 036 – Zweiten Ausbauschritt festgelegt (05.12.2026)
- Tool: ChatGPT/Dot (Sam). Zweck: für Kapitel 8 zwischen Vertiefung der Abholuntersuchung und Erweiterung auf verspätete Lieferungen entscheiden.
- Menschliche Entscheidung: „Zuerst die Abholuntersuchung verbessern“. Verspätete Lieferungen bleiben daher zurückgestellt. Eine Quelle würde erst nach belegtem Bedarf ausgewählt; keine Umsetzung im Assignment.

## 037 – Abgabeentwurf gegen Originalanforderungen gegengeprüft (05.12.2026)
- Tool: ChatGPT/Dot (Sam). Zweck: Vollständigkeit der acht Kapitel, Begründung der adaptiven Quellenwahl und Kosten-Nutzen-Modell vor der Abgabe prüfen.
- KI-Beitrag: Ein konkretes Beispiel für eine inhaltsabhängige Quellenwahl, faire Bedingungen für die feste KI-Baseline sowie die vorhandene Sensitivitätsrechnung in den englischen Entwurf übernommen. PDF-Seitengrenze nicht als Zielumfang behandelt; keine Testergebnisse ergänzt.

## 038 – Architektur in Struktur- und Ablaufsicht präzisiert (05.12.2026)
- Menschliche Vorgabe: Architektur als UML-Aktivitätsdiagramm und Komponentendiagramm verständlicher machen.
- Tool: ChatGPT/Dot (Sam). Zweck: Beide Sichten in den Projektentwurf und als gemeinsame Architekturabbildung in die englische Prüffassung aufnehmen. Verantwortlichkeiten, Schnittstellen und Fehlerpfade sichtbar gemacht; keine Implementierung oder Tests.

## 039 – Zeit- und Kostenvergleich nach Falltypen (05.12.2026)
- Tool: ChatGPT/Dot (Sam). Der Nutzer hinterfragte die optimistischen Zeitannahmen und beauftragte die Recherche. Veröffentlichte Analogfälle, technisch bedingte Wartezeiten und modellierte Spannen wurden getrennt; die Darstellung in drei Fällen wurde bestätigt.
- Die Abgabegrafik unterscheidet manuelle Referenzzeit, Systemlaufzeit und Kostensensitivität. Keine Testfälle ausgeführt, keine Produktionswerte oder Einsparungen als gemessen dargestellt.

## 040 – Reviewer-facing prompt selection and corrections (06.12.2026)

- **Sources checked:** the original analysis conversation, the Ecovium Work conversation “Evaluation entwerfen,” the relevant Dot messages, and the assignment PDF. This public log omits private conversation URLs.
- **Feature signal:** the Dot instruction to interpret existing conversation notes and transcripts distinguished read-only v1 from a future, bounded request for missing evidence. The first release did not gain authority to contact anyone or change shipment records.
- **Selection:** the release summary in [section 7](../02-design/07-your-ai-working-log.md) replaces the generic request to summarise with a verified Work reply choosing the three-way comparison, the Dot instruction challenging the economics, and the Dot instruction keeping the cases theoretical. Original German is unchanged; English translations are labelled.
- **Candidate judgment:** Fabian selected “Vorteil bei einem, kein Nachteil beim anderen” in the Dot chat (“An advantage on one measure, no disadvantage on the other”). The two measures were grounded decision quality and active review/rework; safety and acceptable cost remained separate conditions. The matched pair makes explicit when fixed order can tie.
- **Errors, evidence and response:** the first ChatGPT analysis made the prototype claim documented in 001; the original brief limits extra credit for time and makes code optional. The Dot proposed two trial runs and deriving a threshold from them; Fabian instructed the Dot not to run the cases. No execution, empirical saving, or fabricated personal rejection is recorded.

## 041 – Work setup, first use of OpenAI Dots, and revised prompt selection (06.12.2026)

- **Work first:** Fabian used Codex in Work to set up the Ecovium project and do the initial research, including product discovery and comparison of feature candidates. Work conversations also record his choice of the fixed-order AI comparison.
- **Dots to finish:** Fabian then tried OpenAI Dots for the first time to see how it worked on a real assignment. He used his Dot, Sam, to finalise the submission and iterate on proposals, design, diagrams and wording. He particularly valued being able to continue reviewing suggestions and making decisions from his phone while travelling. This is his account of the workflow, not a measured productivity claim.
- **Prompt selection:** The timing prompt in entry 040 remains part of the project history. The submission now uses the following Dot prompt instead because it shows a concrete product decision: interpret existing approved notes in v1, while deferring active requests for missing facts. No autonomous contact, record changes or new transcription were added to v1.

> Der Agent soll außerdem unstrukturierte Daten (Gesprächsnotizen, Transkripte usw.) lesen und verstehen können um auf ein Ergebnis zu kommen. Dokumentiert soll außerdem werden, dass nächste Schritte in der Entwicklung sein können dem Agent einen eigenmächtigen Handlungsspielraum zu geben (z. B. aktive Nachfrage bei Personen/Systemen etc. wo eventuell Daten fehlen usw.)

**English:** “The agent should also read and understand unstructured data (call notes, transcripts, etc.) to reach a conclusion. Document that a later version could give it some autonomy, for example to ask people or systems for missing information.” I kept reading approved notes in scope for v1 and left active requests for a later version.

## 042 – Final prompt selection (06.12.2026)

Fabian selected two prompts for the submission: the scope decision about notes and transcripts (041), and the timing research request (039–040), in that order. The short comparison choice and the prompt limiting tests to paper cases remain historical records, not featured examples. The submission still records that Fabian declined trial runs and no cases were executed.

> Die Zeitannahmen wirken noch sehr optimistisch (4 Minuten pro Fall und runtime der Agents.) Recherchiere wie lange ein dispatcher in der Regel für so einen falls benötigt und wie lange ein Agent in den jeweiligen Fällen bräuchte. In welchen Fällen ist adaptiv schneller/günstiger als feste Reihenfolge usw

**English:** “The time assumptions still seem very optimistic (four minutes per case and the agents’ runtime). Research how long a dispatcher usually takes on a case like this and how long an agent would need in each case. When is an adaptive approach faster or cheaper than a fixed sequence, and so on?” This led to separate estimates by case type and showed when a fixed sequence could be faster or cheaper.

## 043 – Corrections and rejected work in the submission (06.12.2026)

- **Timing (039–040):** Fabian challenged the four-minute case estimate and the agent runtime assumptions. The revised cost section separates manual effort from system runtime and uses case-specific ranges, labelled as estimates rather than measurements.
- **Architecture (038):** Fabian found the design too vague and asked for a component view alongside the activity diagram. He later found the PDF activity diagram too cluttered and asked for descriptions that would also make sense to nontechnical stakeholders without the project background. The final document keeps two diagram views and uses simpler wording.
- **Trial runs (032):** The Dot proposed two trial runs and a time threshold. Fabian instructed the Dot not to run the cases. The revised plan describes test cases and assumptions only; no pilot or benchmark took place.
- Chapter 7 now uses these decisions instead of leading with the narrower prototype correction, which remains in entry 001. The two selected prompts in 042 are unchanged.
