# Gemeinsames Brainstorming – Erkennung und Untersuchung

Stand 05.12.2026. Der Nutzer möchte eine durch einen einfachen Backend-Job deterministisch erzeugte Vorschlagsliste und fragt nach systemübergreifender Datenerfassung, Kontext und Aufzeichnungen wie Telefonaten. Diese Notizen enthalten Vorschläge und offene Entscheidungen, keine unterstellten Plattformfähigkeiten.

## Vorschlagsliste

Für das gewählte Feature A periodisch prüfen: aktueller Zeitpunkt nach Ende des gültigen Abholfensters plus Toleranz, keine verlässliche Abholbestätigung und Sendung nicht storniert oder abgeschlossen. Ergebnis: „möglicherweise überfällige Abholung“, nicht „nachweislich nicht abgeholt“. Zeitzonen, spätere Terminänderungen, Liefer-/Abholstatus, unvollständige Feeds, verspätete Ereignisse und Datenfrische berücksichtigen. Job je Tenant ausführen; Liste nur berechtigten Nutzern anzeigen; wiederholte Läufe dürfen keine doppelten Einträge erzeugen und müssen erledigte Fälle aktualisieren oder entfernen. Die PDF gibt den Job Runner vor; Liste kann logische Abfrage oder gespeicherte Projektion sein, noch offen.

Der Nutzer hat klargestellt: Gemeint sind **Abholungen**. Eine Erweiterung auf Liefertermine ist nicht Teil dieser Auswahl.

## Kontextquellen und Schwierigkeiten

| Kontext | Erfassung/Abruf | Möglicher Beitrag des Modells | Grenzen |
|---|---|---|---|
| Termin, Status, Statushistorie | über autorisierte strukturierte Abfragen | widersprüchliche Ereignisse verständlich einordnen | Statuszuordnung und aktueller Termin deterministisch; Ereigniszeit und Empfangszeit getrennt |
| Carrier-/Lager-Mitteilung | bereits zugeordnete, zugelassene Nachricht per Schnittstelle | freie Formulierungen und bezogene Termine interpretieren, Belege nennen | keine freie Suche über Tenants; fremder Text ist untrusted input |
| Telefonat | bereits vorliegende, sendungsbezogene Gesprächsnotiz; sie kann auch aus einem aufgezeichneten Telefonat abgeleitet worden sein | mögliche Absprachen erkennen, Unsicherheit und Widerspruch markieren | Für das Szenario vorhandenen, freigegebenen Text annehmen; die Erfassung, Aufzeichnung und Transkription sind nicht Gegenstand dieses Features. Zugriff nur gemäß Policy/Berechtigung |
| Herkunft und Zuordnung | feste Sendungsreferenzen, verlässliche IDs und Zeitstempel | auf unklare oder widersprüchliche Zuordnung hinweisen | bloße Textähnlichkeit darf keine fremde Sendung freigeben oder sicher zuordnen |

Weitere Knackpunkte: unterschiedliche Statuscodes, widersprechende Quellen, nachträglich eintreffende Ereignisse, unklare Zeitzonen, fehlender Kontext und widersprüchliche Absprachen. Kontaktinhalte können sensible Daten und manipulative Anweisungen enthalten. Ein Belegverweis beweist noch nicht, dass die Interpretation stimmt. Der Agent soll unzureichende Evidenz benennen und keine unbestätigten Ergebnisse als Fakten ausgeben.

## Einordnung für die Begründung

Gesprächsnotizen, auch aus aufgezeichneten Telefonaten abgeleitete, sind ein Beispiel für unstrukturierte Evidenz. Ihre sprachliche Interpretation kann den Nutzen von AI begründen; sie allein macht einen Schritt noch nicht agentisch. Der agentische Teil des bisherigen Vorschlags ist die adaptive Wahl eines nächsten erlaubten Informationsabrufs oder der begründete Abbruch. Annahme für das Beispiel: Eine autorisierte, sendungsbezogene Textnotiz liegt bereits vor. Eine neue Telefonie-/Aufzeichnungsintegration oder Transkription ist für diese Begründung nicht zu bauen. Welche Datenquellen genau das MVP umfasst und wie der Zugriff umgesetzt wird, bleibt Teil der gemeinsamen Ausgestaltung.

Der Nutzer konkretisiert den Ergebnisumfang am 05.12.2026 auf **eine Handlungsempfehlung und eine Zusammenfassung jeder abgefragten Quelle**, zusätzlich zur adaptiven Auswahl der Quellen. Die operative Entscheidung liegt bei der Disposition. Begründung, Darstellung von Unsicherheit und fehlender Evidenz sowie mögliche Kategorien bleiben Teil der gemeinsamen Diskussion.

Der regelbasierte Vergleich erhält dieselben zugelassenen Quellen, Berechtigungen und verfügbaren Daten, aber eine feste Abfragereihenfolge und Regeln. Beide Lösungen können den Text anzeigen; das Modell kann zusätzlich sprachliche Deutung und adaptive Auswahl leisten. Nutzen und Fehler müssen anhand derselben Szenarien verglichen werden.
