# Product Discovery

**Stand 05.12.2026.** Öffentliche Quellen beschreiben Prozesse und Anbieterangebote, keine validierte Nachfrage bei ecovium-Kunden und keine Schnittstellen des Assignment-Szenarios. Die nachfolgenden Rollen, Abläufe und Beispieldaten sind Hypothesen; Fälle sind synthetisch.

## Öffentliche Anhaltspunkte

- ecovium beschreibt Multicarrier-Sendungsverfolgung einschließlich Harmonisierung von Statuscodes sowie die Analyse von Sendungsstatus und Carrier-Performance ([S4](../00-project/sources.md)). Dies macht den Kontext plausibel; der Mehrwert eines neuen Features muss über eine weitere Statusanzeige hinausgehen. Keine Aussage über konkrete Kundenprobleme oder Datenzugriffe.
- GS1 unterscheidet die finale Statusmeldung zur Zustellung von unterzeichneten Transportdokumenten, die als Nachweis dienen und vom Logistikdienstleister archiviert werden können ([S5](../00-project/sources.md), Abschnitte 3.6.3.6 und 3.6.5.3). Ein Status „zugestellt“ belegt nicht, dass ein benötigtes Nachweisdokument im betrachteten System verfügbar ist; akzeptable Nachweise hängen vom Prozess ab.
- Oracle dokumentiert Abholtermine getrennt von geplanten Zeiten sowie Ereignisse wie „Picked Up“, „Delivered“ und „Delayed“ ([S6 und S7](../00-project/sources.md)). Das illustriert mögliche Daten und vorhandene Regelautomatisierung in einem anderen Produkt, belegt aber keine identischen Datenfelder oder Funktionen in ecovium.

## A – Verdacht auf verpasste Abholung

**Persona/Auslöser:** Disponentin öffnet eine Sendung, deren bestätigtes Abholzeitfenster abgelaufen ist und für die keine verlässliche Abholbestätigung vorliegt. Das ist zunächst ein *Verdacht*: Ein fehlender Scan kann verspätete Datenübermittlung bedeuten.

**Hypothese zum heutigen Ablauf:** Zeitfenster und letzte Statusereignisse prüfen; Carrier-Meldungen und interne Notizen vergleichen; bei Widerspruch oder fehlendem Nachweis manuell bei verantwortlicher Stelle nachfragen. Wie häufig und aufwändig das tatsächlich ist, ist unbekannt.

**Minimal benötigte Daten (nicht zugesichert):** tenantautorisierte Sendungs-ID, aktuelles und historisches Abholzeitfenster mit Zeitzone, Zeitstempel und Herkunft von Ereignissen, gegebenenfalls verknüpfte Carrier-Mitteilungen und interne Notizen. Sichtbarkeit, Aktualität und Zuordnung sind Annahmen. Kein beliebiger Postfachzugriff erforderlich.

**Enges MVP:** Eine vom Menschen gewählte verdächtige Abholung read-only untersuchen; gezielt aus wenigen erlaubten, sendungsbezogenen Quellen Belege abrufen; belegte nächste Prüfschritte, Unsicherheit und Widersprüche anzeigen. Kein autonomes Umbuchen, keine Nachricht an Dritte, keine Ursachenbehauptung ohne Beleg.

**Wert-/Risikohypothese:** Weniger manuelle Recherche und schnellere Priorisierung sind möglich; falsche Diagnosen, veraltete Zeitfenster oder übersehene Scans könnten Fehlentscheidungen auslösen. Regeln können einfache Fälle ggf. bereits vollständig lösen.

## B – Fehlender Zustellnachweis

**Persona/Auslöser:** Mitarbeitende im Transport-/Kundenservice bearbeiten eine als zugestellt markierte Sendung, für die nach einer angenommenen Wartefrist kein zugeordneter erforderlicher Zustellnachweis sichtbar ist. Ein fehlendes Dokument beweist weder, dass die Zustellung scheiterte, noch dass kein Nachweis beim Carrier existiert.

**Hypothese zum heutigen Ablauf:** Status, Dokumentindex und zugehörige Carrier-Rückmeldung prüfen; bei unklarer Zuordnung oder widersprüchlichen Angaben manuell klären. Der konkrete Ablauf und wirtschaftliche Nutzen sind offen; eine Verbindung zu Abrechnung oder Reklamation ist eine mögliche, nicht validierte Folge.

**Minimal benötigte Daten (nicht zugesichert):** autorisierte Sendungsreferenz, Zustellereignis mit Herkunft und Zeit, Dokument-Metadaten/Zuordnung, verfügbare verknüpfte Carrier-Notizen; Dokumentinhalt nur falls wirklich erforderlich und freigegeben. Keine Gültigkeitsbewertung als Rechtsaussage.

**Enges MVP:** Für eine ausgewählte Sendung erlaubte Fundstellen auflisten, Zuordnungs- bzw. Statuswidersprüche hervorheben und einen nächsten manuellen Prüfschritt empfehlen. Keine automatische Carrier-Kontaktaufnahme, kein Dokumentenversand, keine endgültige Aussage zur rechtlichen Gültigkeit.

**Wert-/Risikohypothese:** Weniger Sucharbeit ist möglich; falsche Zuordnung oder verfrühte Eskalation wegen verzögerten Uploads wäre schädlich. Wenn verlässliche IDs und Regeln reichen, ist ein Agent schwer zu rechtfertigen.

## Vergleich auf denselben synthetischen Fällen

Die Baseline erhält exakt dieselben Daten, Rechte und Fristen: deterministische Fallprüfung, feste Abfragereihenfolge, Status-/Zeit-/Referenzvergleich, Belegliste und regelbasierte Hinweise; bei Widerspruch oder Unsicherheit Übergabe an einen Menschen. Der Agent ergänzt ausschließlich begrenzte adaptive Auswahl aus denselben zugelassenen read-only Abfragen und eine belegte Zusammenfassung. Beide geben Quellen und Zeitstempel aus und führen keine Aktionen aus. Nachfolgende Ergebnisse sind erwartete Soll-Reaktionen, keine Testergebnisse.

| Kandidat / Fall | Evidenz | Baseline: Soll | Agent: zusätzliche Hypothese und Grenzen |
|---|---|---|---|
| A normal | Zeitfenster abgelaufen, kein Scan; Carrier meldet explizit „Fahrzeug verspätet“ | Meldung und Quelle zeigen, keine gesicherte Nichtabholung; manuell Verspätung prüfen | Kaum Mehrwert: dieselbe Meldung verknüpfen; keine Ursachensicherheit |
| A Widerspruch | Fenster 10–11 Uhr, spätere Carrier-Notiz „Termin auf 14 Uhr verschoben“, kein Scan; Bestätigungsstatus unbekannt | Beide Zeiten und Widerspruch zeigen; manuell neuen Termin bestätigen | Je nach Inhalt gezielt Historie oder Terminbestätigung nachschlagen; unverifizierte Änderung als Hypothese kennzeichnen |
| A unzureichend | Überfällig, Feed seit Stunden nicht aktualisiert, keine verknüpfte Mitteilung | Datenfrische anzeigen, manuell klären | Abbrechen und Datenlücke benennen; keine erfundene Ursache |
| B normal | „Delivered“; Index meldet keinen POD; Carrier-Notiz nennt Upload ausstehend | Fehlenden Indexeintrag und Notiz anzeigen, ggf. Wartefrist prüfen | Wenig Mehrwert, wenn die Regel die Meldung bereits erfasst |
| B Widerspruch | Index ordnet Dokument anderer Referenz zu; Notiz nennt abweichende Referenz | Zuordnung nicht übernehmen, Konflikt und Quellen anzeigen | Darf gezielt erlaubte Metadaten/Historie prüfen, niemals aus Ähnlichkeit allein Zuordnung bestätigen |
| B unzureichend | Zustellstatus vorhanden, Dokumentindex oder Carrier-Feed nicht verfügbar | Fehlende Quelle anzeigen und manuelle Prüfung | Abbrechen und fehlende Quelle benennen; „kein POD existiert“ wäre unbelegt |

## Wie der Mehrwert überprüft würde

Vor einer belastbaren Produktentscheidung eine kleine, von Fachpersonen bewertete Fallmenge mit Normal-, verspäteten, widersprüchlichen und unvollständigen Daten erstellen, auf beide Varianten blind oder in ausbalancierter Reihenfolge anwenden und korrekte nächste Prüfschritte, belegte Aussagen, sichere Enthaltungen, Bearbeitungszeit, Kosten und Fehlzuordnungen vergleichen. Zuerst eine Schwelle für akzeptable Qualität und messbaren Zusatznutzen festlegen; bei keinem relevanten Vorteil Regeln bevorzugen. Synthetische Fälle testen Verhalten, beweisen aber weder Häufigkeit noch Geschäftswert. Konkrete Stichprobengrößen und Schwellen sind noch nicht festgelegt.

## Ergebnis

Die ursprüngliche **vorläufige AI-Empfehlung** war A: zeitkritischer Auslöser und klarer Unterschied zwischen fehlendem Ereignis und tatsächlich ausgefallener Abholung. B ist enger dokumentenbezogen, könnte aber besonders gut durch Index- und Zuordnungsregeln abgedeckt sein. Das ist eine qualitative Einschätzung, kein empirisch belegter Vorsprung. Der Nutzer hat inzwischen A gewählt; Bedingungen und Alternativen: [Auswahlvergleich](feature-selection.md).
