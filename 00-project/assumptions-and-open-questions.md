# Annahmen und offene Fragen

Unklarheiten dürfen für das Assignment durch plausible, explizite Annahmen aufgelöst und im Szenario als gegeben behandelt werden; eine reale Validierung ist keine Voraussetzung. Die Annahmen sind von tatsächlichen Aussagen über ecovium zu unterscheiden. Künftige Lösungsansätze, Probleme und wesentliche Gestaltungsentscheidungen gemeinsam mit dem Nutzer besprechen; Fragen an ecovium sind laut PDF optional.

| Frage / Hypothese | Status | Nächster Schritt |
|---|---|---|
| Gibt es ein wiederkehrendes, teures operatives Problem bei A oder B? | unvalidiert; öffentlicher Prozesskontext recherchiert | keine Kundennachfrage behaupten; bei Gelegenheit mit Nutzern validieren |
| Welche Rolle startet die Untersuchung und was tut sie heute? | Disposition und manueller Ablauf für A als Hypothese skizziert | mit Fachwissen oder geeigneten Fällen plausibilisieren |
| Sind Status, Zeitangaben, Dokumente, Berechtigungen und Herkunft abrufbar? | unvalidiert | minimal notwendige Daten und realistische Verträge als Annahmen formulieren |
| Wo übertrifft adaptive Suche feste Regeln oder eine feste Quellenreihenfolge mit KI? | acht synthetische Evaluationsspezifikationen, nicht ausgeführt | bei späterer Implementierung gemäß [Kapitel 5](../02-design/05-how-you-would-know-it-works.md) prüfen; für die Abgabe nur Annahmen |
| Welche Daten müssen intern bleiben, welche vom Modell verarbeitet werden? | Nutzer nimmt für das Szenario ein DSGVO-konformes Modell ohne Datenspeicherung und Training auf den übermittelten Daten an; feste Auswahl für Termine, Status und verknüpfte Mitteilungen bestätigt; Freitexte zunächst nicht eingegrenzt | Umgang mit unnötigen Angaben im vollständigen Freitext und intern verbleibende Daten gemeinsam klären; keine reale Plattform- oder Anbieterfähigkeit behaupten |
| Welche Fälle erfordern Abbruch oder menschliche Eskalation? | Nutzer tendiert bei unzureichender Evidenz zu manueller Klärung als Empfehlung und geht davon aus, dass der Agent fehlende Informationen zunächst nicht selbst anfordert | Kriterien für unzureichende Evidenz, weitere Fehlerfälle und konkrete Tests gemeinsam ausarbeiten |
| Sind Zeit-, Tool- und Ausgabenlimits technisch zuverlässig durchsetzbar? | Nutzer bestätigt Kosten inklusive Ausnahmen, Modell- und Quellenaufrufe sowie aktive Laufzeit; Grenzwerte konfigurierbar, Änderungen gelten erst bei einem neuen Durchlauf; Wartezeit auf Freigabe separat | Messdefinitionen, technische Durchsetzung, Freigabeberechtigung und Gateway-Fähigkeiten gemeinsam klären |
| Wie viel Zeit wurde tatsächlich verwendet? | unbekannt | nur verlässlich bekannte Angaben nachtragen |
| Welches Feature wählt der Nutzer? | A am 05.12.2026 ausgewählt | konkrete Produkt- und Architekturannahmen weiter prüfen |
| Vorschlagsliste für überfällige Abholungen | Nutzer wünscht deterministische Erkennung per Job; Details offen | Toleranz, Aktualität, Statuszuordnung, Wiederholung und Auflösung gemeinsam festlegen |
| Abholung oder Lieferung? | Nutzer hat Abholungen klargestellt | Vorschlagsliste auf Abholungen beziehen |
| Schnittstellen und Aufzeichnungen | Gesprächsnotizen, auch aus aufgezeichneten Telefonaten abgeleitet, als Beispiel unstrukturierter Daten für die Begründung | Bereits vorhandenen, autorisierten und sendungsbezogenen Text annehmen; konkrete MVP-Quellen gemeinsam festlegen; keine neue Telefonieintegration voraussetzen |
| Wie lassen sich falsche oder manipulative Inhalte erkennen? | Nutzer möchte das berücksichtigen, aber nicht abschließend ausarbeiten | mögliche Signale und Grenzen skizzieren; keine zuverlässige Erkennung behaupten |
| Wie werden Konfidenz und Informationsbedarf beurteilt? | Nutzer wünscht adaptive, möglichst sparsame Quellenauswahl für hohe Konfidenz | Evidenz, Widersprüche, Abbruch und Darstellung gemeinsam konkretisieren; Modellselbsteinschätzung nicht als validierte Wahrscheinlichkeit behandeln |
| Was wird für Logging und Tracing aufbewahrt? | Nutzer schließt sensible Daten im Log aus; als bestätigte Szenarioannahme sind freigegebene Quellen bereits versioniert abrufbar und der Verweis bezeichnet die verwendete Version | sonstige Metadaten, Zugriff und Speicherfrist gemeinsam klären; keine sensiblen Inhalts-Snapshots im Log; Annahme nicht als ecovium-Tatsache darstellen |
| Was passiert, wenn an einer Grenze kein neuer Zwischenstand erzeugt werden kann? | Nutzer bestätigt: letzten verfügbaren Zwischenstand anzeigen; falls keiner vorhanden ist, ausdrücklich darauf hinweisen | technische Verfügbarkeit des Zwischenstands sowie Umgang mit Timeout und nicht ausreichendem Budget für Ergebnisgenerierung klären |
| Wie werden Quellenausfälle und manuelle Ergänzungen behandelt? | begrenzte Wiederholungen; bei Blockierung Disposition informieren; manuelle Ergänzung mit Herkunft und Zeitpunkt in der Session, nicht dauerhaft gespeichert oder versioniert, bei Verlust erneute Eingabe möglich; Verwendung ohne sensible Inhalte im Log erwähnt | Retry-Zahl und Abstände, Blockierung, Berechtigung und Session-Umsetzung gemeinsam klären; Inhalt ist später aus dem Log nicht rekonstruierbar |

## Evaluationsannahmen: Zeit und Kosten (nur Rechenbeispiel)

Aktive Dispositionszeit umfasst Prüfung, Korrektur und manuelle Nachrecherche. Systemlaufzeit separat messen; sie zählt nur zur blockierenden Dauer, wenn nachfolgende Arbeit davon abhängt. Freigabewartezeit und externe Antworten separat ausweisen. Inkrementelle technische Kosten umfassen Quellenabrufe, Compute sowie Modellaufrufe für Planung und Auswertung einschließlich Wiederholungen. Im Beispiel bleiben Entwicklung und gemeinsame Plattformkosten außen vor.

Annahme: 45 €/Stunde bzw. 0,75 €/Minute für die Disposition, keine ecovium- oder Anbieterpreise.

| Variante | Aktive Dispositionszeit | Systemlaufzeit | Technische Kosten | Arbeitszeit + technische Kosten |
|---|---:|---:|---:|---:|
| A: feste Regeln | 4 min | 2 s | 0,01 € | 3,01 € |
| B: feste Reihenfolge + KI | 3 min | 8 s | 0,03 € | 2,28 € |
| C: adaptive Reihenfolge + KI | 2 min | 12 s | 0,05 € | 1,55 € |

Wenn C bei gleicher Qualität tatsächlich eine Minute spart, wäre C gegenüber B rechnerisch 0,73 € pro Fall günstiger. Ohne Zeitgewinn wäre C 0,02 € teurer und systemseitig vier Sekunden langsamer; dann müsste ein nachgewiesener Qualitätsgewinn die Mehrkosten und die Laufzeit rechtfertigen. Für einfache Fälle mit ausreichender Primärevidenz zunächst keinen Zeitgewinn durch C annehmen. Die acht Fälle sind nicht repräsentativ; aus den angenommenen Werten keine Produktionsersparnis extrapolieren. Arbeitszeiten, Kosten und akzeptable Latenz später validieren.

**Datenabgrenzung für Version 1:** [D13](decisions.md#d13--daten--und-schutzgrenze-für-version-1) schließt Rohaufnahmen, Zugangsdaten, Berechtigungsinternals und fremde Datensätze aus dem Modellkontext aus. Freigegebene, sendungsbezogene Textnotizen bleiben zulässig. Offen bleiben die Minimierung innerhalb zugelassener Texte und die konkreten Mechanismen zur Durchsetzung der Kostengrenze.

[Aufwand, Laufzeit und Kostensensitivität als Diagramm](../03-delivery/figures/pickup-effort-and-cost.svg). Kapitel 4 der Abgabefassung zeigt drei Fallklassen; Kapitel 5 trennt davon die Testfälle und Nutzenhypothesen. Die frühere Tabelle oben illustriert nur den Rechenweg; sie setzt weder typische Laufzeiten noch erwartete Restarbeit fest.

**Recherche-Update:** Die bisherigen Einzelwerte sind keine typischen Laufzeiten. [Quellenlage, fallbezogene Spannen und Sensitivität](../02-design/evaluation-timing-and-cost-research.md) sind Grundlage der bestätigten Darstellung. Empirische Validierung bleibt offen.
