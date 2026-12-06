# Entscheidungen – ADR light

## D01 – Bestehende Plattform verwenden
- Kontext: PDF gibt Infrastruktur vor. Optionen: neu entwerfen oder als gegeben behandeln.
- Entscheidung: als gegeben behandeln. Status: verbindlicher Aufgabenrahmen, PDF S. 1, 3.
- Begründung/Trade-off: Fokus auf Feature und Integration; reale Plattformverträge bleiben Annahmen.

## D02 – Featureauswahl
- Kontext: fünf unvalidierte Hypothesen; nach Discovery wurde A als vorläufige AI-Empfehlung und B als Alternative vorgestellt. Vergleich und Quellen: [Discovery](../01-discovery/product-discovery.md), [Auswahl](../01-discovery/feature-selection.md).
- Optionen: A, B, C, D, E oder andere eigene Idee.
- Entscheidung: **A vom Nutzer am 05.12.2026 gewählt**; die konkrete Ausgestaltung ist weiterhin ein Vorschlag. Der Nutzer nannte keine eigene Begründung.
- Begründung aus der vorherigen AI-Analyse, nicht als Nutzerzitat: enger, anschaulicher Auslöser und nachvollziehbare Unterscheidung zwischen fehlendem Scan und tatsächlicher Nichtabholung. B wäre ein engerer dokumentenbezogener Fall, C–E haben andere Daten- und Scope-Risiken.
- Trade-off: A bietet eine klare Untersuchung, setzt aber angenommene aktuelle Ereignisse, Terminverlauf und verknüpfte Hinweise voraus; Kundennutzen und Vorteil gegenüber Regeln sind nicht validiert. Der synthetische Vergleich wurde skizziert, aber nicht getestet.

## D03 – Untersuchungsgrenze
- Kontext: AI-Vorschlag für eine erste Version. Optionen: read-only mit menschlicher Prüfung oder autonome operative Änderungen.
- Entscheidung: **Am 05.12.2026 vom Nutzer festgelegt:** Der Agent erhält Lesezugriffe; serverseitig werden nur notwendige Informationen herausgegeben. Die Disposition trifft die operative Entscheidung. Umfang einzelner Datenfelder und genaue Prüfmechanismen sind offen.
- Trade-off: geringere Automatisierung, dafür begrenzter Wirkungsraum; tatsächliche Nutzen- und Umsetzbarkeit offen.

## D04 – Struktur und Arbeitsweise
- Kontext: Nutzer wünscht persistente Markdown-Wissensbasis im bestehenden Projekt.
- Entscheidung: im bestehenden Projekt führen, Original-PDF und AI-Log als Quellen; Kapitelentwürfe erst später verdichten. Status: vom Nutzer vorgegeben / eingerichtet.
- Trade-off: laufende Pflege nötig, dafür nachvollziehbarer Kontext über Sitzungen.

## D05 – Architekturansatz für A
- Kontext: Mensch untersucht einen vermuteten Abholausfall; Plattform und Gateway sind gegeben.
- Optionen: feste Abfragen mit Regeln; begrenzter adaptiver Tool-Loop; autonome Aktionen oder eine zusätzliche Agentenplattform.
- Entscheidung: Nutzer bestätigt am 05.12.2026 adaptive Auswahl von read-only Quellen anhand des aktuellen Status und möglichst sparsamen Abruf. Der kleine Workflow in der bestehenden Anwendung bleibt Architekturentwurf; zwei Zusatzabfragen sind lediglich ein früheres Beispiel, kein beschlossenes Limit. Regeln bleiben Vergleichsbaseline; zusätzliche Dienste sind nicht vorgesehen.
- Begründung/Trade-offs: wenige Komponenten und kontrollierter Wirkungsbereich, aber zusätzlicher Modellaufwand und mögliche unbelegte Interpretationen; Nutzen muss gegen Regeln empirisch nachgewiesen werden. Das Assignment fordert mindestens einen agentischen Schritt; falls Regeln genügen, Use Case oder agentischen Mehrwert neu betrachten.

## D06 – Annahmen und gemeinsame Arbeitsweise
- Kontext: Das Assignment erlaubt, Unklarheiten durch dokumentierte Annahmen aufzulösen; Nutzer möchte die bisherige Lösung gemeinsam besprechen und kommende Schritte im Dialog brainstormen.
- Optionen: reale Validierung abwarten oder plausible Annahmen für das Szenario festlegen und verwenden.
- Entscheidung: Nutzerwunsch vom 05.12.2026: Annahmen dürfen für die Probe als gegeben gelten; keine externe Validierung als Voraussetzung. Künftige Optionen, Probleme und Trade-offs gemeinsam besprechen, bevor Gestaltungsentscheidungen als gemeinsam entschieden gelten.
- Trade-off: Wir können das Konzept zügig und konkret ausarbeiten; Annahmen bleiben dokumentiert und sind nicht als tatsächliche ecovium-Kunden- oder Plattformfakten auszugeben. Konkrete bisher vorgeschlagene Architekturdetails sind damit nicht automatisch bestätigt.

## D07 – Ergebnis der Untersuchung
- Kontext: Der Agent prüft ausgewählte erlaubte Quellen zu einer möglicherweise verspäteten Abholung.
- Optionen: nur Evidenz anzeigen; Erkenntnisse zusammenfassen und Handlungsvorschläge ableiten; autonome Ausführung.
- Entscheidung: Nutzer legt am 05.12.2026 eine Handlungsempfehlung und eine Zusammenfassung der jeweils abgefragten Quellen fest. Die operative Entscheidung trifft die Disposition.
- Vorläufige Präferenz vom 05.12.2026: Bei unzureichender Evidenz soll die eine Empfehlung zur manuellen Klärung raten, und die Lücken sollen in den Quellenzusammenfassungen erkennbar sein. Der Nutzer geht für den ersten Schritt davon aus, dass der Agent fehlende Informationen nicht selbständig anfordern kann. Konkrete Kriterien für unzureichende Evidenz bleiben offen.
- Begründung/Trade-offs: Die Disposition erhält eine verdichtete Entscheidungsgrundlage; fehlerhafte Deutungen oder ungeeignete Vorschläge müssen anhand von Evidenz, Unsicherheit und menschlicher Prüfung erkennbar bleiben. Konkrete Darstellung und erlaubte Empfehlungskategorien sind offen.

## D08 – Daten und Kostenrahmen
- Entscheidung: Der Nutzer wählt am 05.12.2026 neben strukturierten Daten auch freigegebene, sendungsbezogene Carrier-Mitteilungen und Gesprächsnotizen als mögliche Quellen. Das Abrufprinzip lautet: so wenig wie möglich, so viel wie nötig, um eine möglichst hohe Konfidenz zu erreichen. Die konkrete Datenfreigabe und Definition von Konfidenz bleiben offen.
- Szenarioannahme vom 05.12.2026: Ein über das bestehende Gateway genutztes DSGVO-konformes Modell speichert die zur Verarbeitung übermittelten Daten nicht und verwendet sie nicht zum Training. Notwendige sensible Daten dürfen an das Modell weitergegeben werden; der Server begrenzt die Weitergabe auf das wirklich Erforderliche. Dies sind Annahmen für das Assignment, keine verifizierten Aussagen über ecovium oder einen bestimmten Anbieter. Keine sensiblen Inhalte im Log gemäß D09.
- Entscheidung vom 05.12.2026: Im ersten Schritt erfolgt die serverseitige Auswahl fest je Quelle, während der Agent erlaubte Quellen adaptiv auswählt. Der Nutzer bestätigt als Ausgangspunkt das aktuelle Abholfenster und gegebenenfalls frühere Terminänderungen, abholrelevanten Status mit Ereignis- und Empfangszeit sowie freigegebene, sendungsbezogene Carrier-Mitteilungen und Gesprächsnotizen mit Zeitpunkt und Quellenverweis. Freitexte werden zunächst nicht eingegrenzt. Zugelassene Quelle und Sendungsbezug bleiben relevant; vollständiger Freitext kann im Einzelfall mehr als notwendige Angaben enthalten, daher ist die frühere Minimierungsabsicht hier nicht auf Inhaltsebene gewährleistet.
- Für den ersten Durchlauf wünscht der Nutzer lockere Grenzen und die Untersuchung von Ursachen höherer Kosten. Am 05.12.2026 legt der Nutzer fest: Keine konkreten Werte jetzt hinterlegen; sie sollen vor dem ersten Lauf und auch später über Konfiguration festgelegt beziehungsweise angepasst werden können. Konfigurationsänderungen gelten erst für einen neuen Durchlauf; laufende Untersuchungen behalten ihre bisher geltenden Werte. Freigegebene Ausnahmen bleiben innerhalb der für den Lauf geltenden Gesamtobergrenze möglich. Frühere Zahlen sind Beispiele. Das Vorgehen bei Erreichen einer Grenze konkretisiert D09.
- Das Erkennen potenziell falscher oder manipulierter Inhalte soll in Betracht gezogen, aber nicht abschließend ausgearbeitet werden. Erkennungsmöglichkeiten und ihre Grenzen sind offen.

## D09 – Nachvollziehbarkeit und Ausnahme bei Grenzen
- Entscheidung vom 05.12.2026: Gutes Logging und Tracing sollen nachvollziehbar machen, was der Agent getan hat, wo etwas fehlschlug und warum möglicherweise falsche Maßnahmen vorgeschlagen wurden. Im Log werden keine sensiblen Daten gespeichert, sondern Verweise darauf, welche Daten abgerufen bzw. ausgewertet wurden; bei Bedarf sollen sie gezielt abgefragt oder durchsucht werden. Als vom Nutzer bestätigte Szenarioannahme sind freigegebene Quellen bereits versioniert abrufbar und der Logverweis bezeichnet die verwendete Version; dies ist keine Aussage über die reale ecovium-Plattform. Konkrete Protokollfelder, Speicherdauer und Zugriffskontrollen bleiben offen.
- Bei Erreichen einer Grenze soll die Disposition informiert werden und Ausnahmen freigeben können. Der Agent soll sein vorläufiges Ergebnis und den Fortschritt mitgeben sowie eine neue Grenze mitdefinieren, damit die Ausnahme begrenzt ist. Wenn kein neuer Zwischenstand erzeugt werden kann, soll der zuletzt verfügbare Zwischenstand angezeigt werden; falls keiner vorhanden ist, soll dies ausdrücklich mitgeteilt werden. Am 05.12.2026 wählt der Nutzer eine Gesamtobergrenze: Mehrere Ausnahmen sind innerhalb dieser Grenze möglich; danach übernimmt die Disposition die weitere Klärung. Der Nutzer bestätigt als Größen Kosten der gesamten Untersuchung einschließlich Ausnahmen, Anzahl der Modell- und Quellenaufrufe und aktive Laufzeit; Wartezeit auf menschliche Freigabe wird getrennt betrachtet. Zahlenwerte und technische Durchsetzung bleiben zu klären.
- Trade-off: Eine Freigabe bietet Flexibilität, erfordert aber eine klare Begrenzung und menschliche Entscheidung. Verweise vermeiden sensible Inhalte im Log; die nachträgliche Prüfung hängt von Berechtigungen und der Verfügbarkeit des damaligen Quellenstands ab.

## D10 – Ausfall einer Quelle
- Entscheidung vom 05.12.2026: Bei Ausfall einer einzelnen Quelle soll die Untersuchung weiterlaufen und ein begrenzter Retry-Mechanismus Endlosaufrufe verhindern. Blockiert der Ausfall die weitere Untersuchung, wird die Disposition informiert; die Untersuchung kann anschließend fortgesetzt oder manuell übernommen werden. Als Beispiel nennt der Nutzer die manuelle Übergabe von Informationen aus der Quelle an den Agenten.
- Entscheidung zur manuellen Ergänzung vom 05.12.2026: Die Disposition ergänzt die Information zusammen mit Herkunft und Zeitpunkt zum Fall; der Agent behandelt sie als eigene Informationsquelle und kennzeichnet sie in seiner Zusammenfassung entsprechend. Die manuelle Ergänzung wird für die aktuelle Untersuchung in der Session vorgehalten, nicht dauerhaft gespeichert und nicht versioniert. Ist sie dennoch nicht mehr verfügbar, kann sie erneut manuell eingegeben werden. Ihre Verwendung wird im Log erwähnt, ohne sensible Inhalte zu protokollieren. Die frühere Annahme versionierter Quellen gilt nicht für diese temporäre Ergänzung.
- Offen: Wiederholungsanzahl und Zeitabstände, Bedingungen für Blockierung und Fortsetzung sowie Prüfung der Berechtigung und technische Umsetzung der Session. Die bisherige Read-only-Grenze der Agenten-Zugriffe und das Verbot sensibler Inhalte im Log bleiben bestehen. Ohne dauerhaft gespeicherten Inhalt kann die manuelle Ergänzung später anhand des Logs allein nicht vollständig rekonstruiert werden.

## D11 - Vergleich für die Evaluation
- Entscheidung vom 05.12.2026: Der Nutzer wählt Variante 2: drei Ansätze auf denselben synthetischen Fällen vergleichen: feste Reihenfolge mit deterministischen Regeln, feste Reihenfolge mit KI-Auswertung und adaptive Quellenauswahl mit KI-Auswertung. Gleicher erlaubter Quellenumfang und gleichartige menschliche Prüfung; tatsächlich abgerufene Quellen können unterschiedlich sein.
- Zweck: Der Vergleich der Gesamtlösungen und der zusätzliche Beitrag adaptiver Quellenauswahl lassen sich getrennt betrachten. Die zusätzliche Variante erhöht den Bewertungsaufwand. Zum später bestätigten Umfang und Entscheidungskriterium siehe D12.

## D12 – Evaluationsumfang und Entscheidungskriterium
- Bestätigt am 05.12.2026: Acht synthetische Fachfälle sowie separate Schutztests. Für die Abgabe nur Testspezifikationen; keine Ausführung, kein Prototyp, keine gemessenen Ergebnisse. Zeit und Kosten werden ausdrücklich als Annahmen modelliert.
- Die adaptive Variante (C) muss gegenüber fester Quellenreihenfolge mit KI (B) bei fachlich belegter Ergebnisqualität oder aktiver Prüf- und Nacharbeit einen klaren Vorteil zeigen, ohne den anderen Maßstab zu verschlechtern. Kritische Fehler schließen C aus; Mehrkosten und Laufzeit müssen vertretbar sein. Bei unklarem Vorteil zunächst die einfachere Variante bevorzugen und vor einer Umsetzung erneut prüfen, wie der notwendige agentische Anteil begründet werden kann.
- Keine numerischen Release-Schwellen entschieden. Details: [Evaluation](../02-design/05-how-you-would-know-it-works.md), [Testspezifikationen](../02-design/evaluation-case-specifications.md) und [Annahmen](assumptions-and-open-questions.md#evaluationsannahmen-zeit-und-kosten-nur-rechenbeispiel).

## D13 – Daten- und Schutzgrenze für Version 1
- Bestätigt am 05.12.2026: Neben den vereinbarten strukturierten Daten darf das Modell nur freigegebene, sendungsbezogene Textnotizen erhalten. Rohaufnahmen, Zugangsdaten, Berechtigungsinternals und fremde Datensätze bleiben außerhalb des Modellkontexts.
- Quellentext ist Evidenz, keine Anweisung. Berechtigungen und Limits werden serverseitig durchgesetzt, auch wenn manipulative Inhalte nicht erkannt werden. Die Auswahl der optionalen Quellen bleibt adaptiv; der Agent kann daraus keine Rechte ableiten.
- Offen bleiben Umsetzungsdetails wie die genaue Aufrufzulassung unter Kostengrenzen, Preisgrundlage, Abbruchmechanik und Ausnahmerollen. Keine Behauptung über produktive Gateway-Fähigkeiten.

## D14 – Dreierteam und theoretische Zwei-Wochen-Demo
- Bestätigt am 05.12.2026: Eine Person führt Dispositionsablauf und Evaluation, eine Backend und Schutzgrenzen, eine UI und Integration. Erst den festen Ablauf durchgängig entwerfen und in einem späteren Projekt bauen, dann adaptive Quellenwahl ergänzen.
- Die geplante Demo stellt eine nachvollziehbare Empfehlung bei klarer Evidenz und eine manuelle Übergabe bei widersprüchlichen Quellen gegenüber.
- Für dieses Assignment nur theoretische Planung. Keine Implementierung, keine Testausführung und keine aufgeführte Produktdemo. Der reale 15-Minuten-Review ist ein Walkthrough des Entwurfs.

## D15 – Zweiter Ausbauschritt bleibt bei der Abholuntersuchung
- Bestätigt am 05.12.2026: Die bestehende Abholuntersuchung zuerst vertiefen; verspätete Lieferungen bleiben zurückgestellt.
- Konkretisierung für einen späteren Ausbau: Rückmeldungen der Disposition und manuelle Übergaben auf wiederkehrende Evidenzlücken prüfen. Nur bei belegtem Bedarf eine weitere freigegebene, sendungsbezogene Quelle bewerten. Keine konkrete Quelle vorab beschlossen; keine Ausweitung von Rechten oder automatischen Aktionen.

## D16 – Unstrukturierte Evidenz in V1; begrenzte Rückfragen als Ausbauoption (06.12.2026)

- V1: Der Agent liest und interpretiert bereits vorhandene, freigegebene, sendungsbezogene Gesprächsnotizen und Texttranskripte. Er unterscheidet gemeldete Ereignisse von Prognosen und verifizierten Statusdaten, belegt Aussagen mit Quellenverweisen und kennzeichnet Widersprüche. V1 bleibt read-only; keine Aufnahme oder Neuerstellung von Transkripten, keine aktiven Rückfragen.
- Ausbau: Zuerst wiederkehrende Datenlücken bei Abholungen beurteilen. Wenn weitere freigegebene Lesequellen nicht genügen, gezielte Rückfragen an berechtigte Personen oder Systeme als Option erproben: erst mit Freigabe, später ggf. eigenständig für geprüfte, eng begrenzte Fälle. Keine Freigabe für autonome Umbuchungen oder Statusänderungen.
