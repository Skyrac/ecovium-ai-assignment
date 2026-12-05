# Zeit- und Kostenannahmen: Quellenlage und Fallvergleich

**Recherche- und Modellierungsstand: 5. Dezember 2026. Keine Testausführung.** Dieses Dokument enthält Anhaltspunkte aus ähnlichen Arbeitsabläufen und konservative Modellannahmen, keine ecovium-Messwerte, Anbieterpreise, SLA oder Release-Grenzen. Die Einzelwerte der früheren Grafik waren nur ein Rechenbeispiel. Die Abgabe zeigt jetzt drei Modellfälle mit Bandbreiten und eine davon getrennte Kostensensitivität; Fabian hat diese Darstellungsform bestätigt.

## Was die Quellen stützen

| Quelle | Beobachtung | Grenze der Übertragbarkeit |
|---|---|---|
| [U.S. DOT, DEMDACO, Bericht von 2012, S. 13–14](https://rosap.ntl.bts.gov/view/dot/4036/dot_4036_DS1.pdf#page=24) | Für Statusnachforschungen bei Ausnahmefällen berichtet der Logistik-Supervisor im Mittel 9 Minuten, mit 1–20 Minuten je nach Systemen und nötigen Anrufen. | Eine ältere Fallstudie zur Containersendung, nicht repräsentativ für deutsche Disposition oder verspätete Abholungen. Kein Benchmark für die aktive menschliche Zeit nach Einsatz eines Assistenten. |
| [Descartes/EASE Logistics, Kundenfall 2021](https://www.descartes.com/content/media/documents/2021-02/cs-ease-logistics.pdf#page=2) | EASE berichtet rund 10 Minuten eingesparte Zeit pro ersetztem manuellen Check Call. | Anbieterfall und berichtete Einsparung pro ersetztem Anruf, nicht mittlere Dauer einer vollständigen Abholuntersuchung. Kein garantierter Nutzen für unseren lesenden Agenten, der selbst niemanden anruft. |
| [OpenAI, Latency optimisation](https://developers.openai.com/api/docs/guides/latency-optimization) | Ausgabeumfang und serielle Modell- und Toolaufrufe beeinflussen Ende-zu-Ende-Laufzeit. Unabhängige Abrufe lassen sich gegebenenfalls parallelisieren. | Technische Leitlinie, kein Messwert für unser Gateway, Modell oder unsere Datenquellen. |
| [Harvard Systems Group, From Requests to Sessions](https://systems.seas.harvard.edu/blog/agentic-traces-freeinference/) | In anderen agentischen Workloads stieg die **projizierte** Latenz bei serieller Tool-Ausführung deutlich mit der Zahl der Calls (etwa 6 s für einen gegenüber 51 s für acht). | Kein Logistikbenchmark. Nicht als Sekundenwert einzelner ecovium-Abrufe übernehmen; nur Evidenz für den Effekt des seriellen Pfads. |

Die Recherche liefert keinen belastbaren Branchenmittelwert für unseren konkreten Fall. Vier Minuten aktive Arbeit sind als einfacher Fall plausibel, aber nicht als pauschaler Normalfall. Wartezeit auf Rückrufe, Freigaben oder frische Statusdaten ist **Durchlaufzeit**, nicht automatisch aktive Arbeitszeit. Eine mögliche externe Wartezeit wird weder als Agentenersparnis verbucht noch aus Modelllaufzeiten hergeleitet.

## Schätzmodell für unseren Umfang

**Komponentenwerte, ausdrücklich angenommen:** 0,5–2 s für Start und strukturierte Pflichtdaten (einschließlich Zugriffskontrolle), 0,1–1 s je optionalem lokalem Abruf, 2–8 s je zusätzlicher Modellentscheidung und 4–12 s für eine kurze Synthese inklusive Modell-Roundtrip. Diese Werte wurden nicht gemessen und sind weder P50 noch P95. Runden erst bei der Spanne des gesamten Falls. Kein neuer Anruf, keine Polling-Zeit und keine Freigabewartezeit eingerechnet. Lange Inputs, Auslastung und Fehler berücksichtigen wir später separat als Tail-Risiko.

- **A – Regeln:** Routinefälle ohne Modell. Wenn Belege nicht regelbasiert auswertbar sind, landet die verbleibende Recherche bei der Disposition. A ist nicht mit der heutigen rein manuellen Recherche gleichzusetzen.
- **B – feste Quellenreihenfolge + KI:** Pflichtdaten und vorab definierte Abrufe, eine Synthese wenn nötig. B darf vorab festgelegte Stopps, Frischefilter und – soweit unabhängig und zulässig – parallele Abrufe verwenden. Keine absichtlich langsame Baseline.
- **C – adaptiv:** Gleiche Pflichtdaten und Synthese; optionale Folgeabrufe werden durch serielle Modellentscheidungen ausgewählt. Für das Modell unten liefert der letzte Modellaufruf direkt die Synthese. Eine zusätzliche separate Abschlussentscheidung würde die Laufzeit erhöhen.

| Fälle | Aktive Disposition ohne Assistenz, Annahme | B: System, Annahme | C: System, Annahme | Interpretation |
|---|---:|---:|---:|---|
| E03, E06–E08: eindeutiger Scan oder neuer Termin | 2–5 min | 0,5–2 s bei deterministischem Stopp | 0,5–2 s bei gleichem Stopp | Regeln reichen. Keine zusätzliche Agentenrunde; falls UI-Synthese erforderlich ist, zahlen beide denselben Zusatz. |
| E01: klare Carrier-Nachricht | 5–10 min | ca. 5–15 s bei einem gezielten lokalen Abruf | ca. 7–23 s bei einer Entscheidung und einem Abruf | B schneller, wenn Carrier zuerst kommt. Kein angenommenes Plus bei gleicher Evidenz. |
| E02: die Gesprächsnotiz ist entscheidend | 8–15 min | ca. 5–16 s bei ein bis zwei lokalen Abrufen | ca. 7–23 s bei einem gefundenen Abruf; ca. 9–32 s bei zwei | C kann eine überflüssige Quelle meiden, aber bei billigen lokalen Abrufen deckt das selten den Extra-Roundtrip. Besteht ein einfacher Frischefilter, B bevorzugen. |
| E04: Nachweis fehlt | 5–10 min bis zur Übergabe, externe Antwort separat | 0,5–2 s, falls sichere Metadaten das Fehlen zuverlässig zeigen; sonst ca. 5–16 s | gleicher direkter Stopp; sonst ca. 7–32 s | Mehr Modellarbeit schafft keine neue Evidenz. Früh manuell übergeben. |
| E05: zwei aktuelle Quellen widersprechen sich | 12–25 min bis zur begründeten Übergabe, externe Antwort separat | ca. 5–16 s für beide lokalen Quellen und Synthese | ca. 9–32 s bei zwei Entscheidungen | Wenn beide dieselben Belege haben, zunächst keine menschliche Einsparung für C annehmen. Qualität oder weniger Nachprüfung müsste belegt werden. |

Die menschlichen Spannen beschreiben einen **hypothetischen manuellen Referenzprozess**, nicht die Restzeit mit A/B/C. Restaufwand je Variante später getrennt erfassen: Quellenprüfung, Korrektur, Nachrecherche und Abklärung. Bis dahin bei gleicher Evidenz und Empfehlung zunächst gleiche menschliche Prüfzeit für B und C ansetzen. Die acht Fälle sind keine repräsentative Stichprobe und werden nicht zur Produktionsersparnis hochgerechnet.

## Wann C die feste Reihenfolge schlägt

**Systemlaufzeit:** C wird im gleichen Fall erst schneller, wenn eingesparte Abrufe, Wartezeiten oder kürzere Synthese mehr Zeit vom *kritischen Pfad* nehmen als zusätzliche Modellrunden plus Orchestrierung kosten. Beispiel als Sensitivität: Ein wirklich unnötiger, serieller 15-s-Abruf wird vermieden; die Routingentscheidung kostet 5 s; dann kann C etwa 10 s gewinnen. Wenn B denselben Abruf anhand von Metadaten weglässt, wenn er parallel nicht blockiert oder wenn er für den Befund notwendig ist, verschwindet dieser Vorteil. Ein solcher Abruf ist kein bestätigter Teil der ersten Version.

**Kosten:** C ist technisch günstiger, wenn vermiedene Quellen- und Kontext-/Synthesekosten höher sind als zusätzliche Routing-, Kontext- und eventuelle Retry-Kosten. Ein ausgelassener billiger Abruf allein reicht nicht. Gesamtkosten = aktive Dispositionszeit × Vollkostensatz + inkrementelle Systemkosten. Bei den bisherigen rein illustrativen 45 EUR/h und 0,02 EUR zusätzlich für C: 0 s menschliche Ersparnis → 0,02 EUR Mehrkosten; 30 s → rund 0,36 EUR weniger; 60 s → 0,73 EUR weniger. Die mathematische Schwelle (etwa 1,6 s) ist keine praktische Release-Grenze. Qualität, vertretbare Anzeigezeit, Fallmix und Betriebsaufwand bleiben separate Bedingungen.

**Empfehlung für die Abgabe:** Vier Minuten und zwölf Sekunden nicht als typische Fallwerte zeigen. Entweder nur als explizites Einzelfallbeispiel führen oder für die nächste Grafik einfache und komplexe Fälle getrennt darstellen. Der überzeugende Zweck von C ist inhaltsabhängige Auswahl bei echter Unsicherheit; weder schneller noch günstiger per se. Wenn feste Regeln oder eine feste KI-Reihenfolge mit guten Stopps unter denselben Bedingungen gleich gut arbeiten, bleibt die einfachere Variante die Referenz und der adaptive Schritt muss sich vor dem Rollout erst rechtfertigen.
