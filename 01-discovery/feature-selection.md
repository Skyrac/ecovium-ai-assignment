# Feature-Auswahl

**Status 05.12.2026: A vom Nutzer ausgewählt.** Die Ausgestaltung ist vorläufig, der Kundennutzen nicht validiert; B bleibt betrachtete Alternative. Einzelheiten und sechs synthetische Fälle: [Discovery](product-discovery.md), tatsächliche Auswahl: [AI-Log](../00-project/ai-working-log.md).

| Kriterium | A: missed pickup | B: missing proof of delivery | C: invoice discrepancy | D: fulfillment blocker | E: document readiness |
|---|---|---|---|---|---|
| Nutzer/Abgrenzung | Disposition, ein überfälliges Abholzeitfenster | Service, eine als zugestellt markierte Sendung ohne sichtbaren Nachweis | Rechnungsprüfung, eine erkannte Abweichung | Lager/Operations, nur mit konkretem Blockertyp eng | Versand, nur mit klarer Dokumentklasse eng |
| Möglicher Wert, unvalidiert | schnellere Einordnung einer zeitkritischen Ausnahme | gezieltere Nachweissuche | schnellere Klärung einer Kostendifferenz | schnellere Auftragsklärung | Vermeidung fehlender Dokumente |
| Größte Datenannahme | Zeitfensterhistorie, Scan und zugehörige Notizen | Status, Dokumentindex und Zuordnung | Vertrags-/Tarifdaten, Rechnungspositionen und Zuschlagsgründe | Blockerstatus, Auftrags- und Bestandskontext | Dokumentpflichten, Typen und Zugriffe |
| Gegen feste Regeln | Reine Überfälligkeit gut regelbasiert; freie widersprüchliche Meldungen könnten adaptive Suche begründen | Fehlt Dokument/ID? oft regelbasiert; unklare Hinweise könnten zusätzliche Suche begründen | Beträge und Toleranzen grundsätzlich regelbasiert; Vertragsinterpretation komplex | Je nach Blockertyp häufig Regeln; ohne Einschränkung zu breit | Fehlende Dokumentarten oft regelbasiert; Dokumentinterpretation vergrößert Scope |
| Hauptrisiko | Fehlender Scan wird fälschlich als gescheiterte Abholung verstanden | Fehlende Datei wird fälschlich als gescheiterte Zustellung/rechtlich ungültig verstanden | sensible Vertragsdaten und komplexe Preislogik | zu viele Ursachen und Systemgrenzen | ähnelt ohne klare Zuspitzung dem PDF-Beispiel Dokumentenextraktion |
| Machbarkeit in wenigen Wochen | plausibel **unter Annahme** dreier einfacher Lesequellen | plausibel **unter Annahme** sauber verknüpfter Metadaten | größere Abhängigkeit von heterogenen Tarifen angenommen | erst nach deutlicher Eingrenzung einschätzbar | abhängig von Dokumentenregeln und gewähltem Umfang |

## Frühere Empfehlung und Entscheidungskriterien

**A untersuchen**, wenn eine zugängliche Abholterminhistorie, aktuelle Events und wenige zugeordnete textuelle Hinweise plausibel angenommen werden können und die adaptiven Nachschläge gegenüber einer festen Checkliste einen prüfbaren Vorteil erwarten lassen. Der enge Vorschlag ist die read-only Untersuchung *einer mutmaßlich verpassten Abholung*, nicht autonomes Exception-Management.

**B bevorzugen**, wenn die Zuordnung zwischen Zustellstatus, Nachweisdokument und Carrier-Hinweisen die besser erklärbare, klarer eingrenzbare Datenbasis bietet und die nächste Aktion ohne Rechtsbewertung gezeigt werden kann.

**Regelbasierte Lösung vorziehen**, wenn strukturierte Status-/Referenzvergleiche und feste Abfragen die relevanten Fälle ausreichend lösen oder der erwartete Zusatznutzen Kosten und Fehlerrisiken nicht rechtfertigt. Das Assignment fordert dennoch für das zu entwerfende Feature mindestens einen agentischen Schritt; falls Regeln genügen, einen anderen geeigneten Kandidaten suchen, statt künstlich AI einzubauen.

Die Nutzerwahl und die von AI vorgeschlagenen Gründe und Trade-offs stehen getrennt im [Entscheidungsregister](../00-project/decisions.md). Keine Punktwerte ohne belastbare Grundlage.
