# Logbuch – was außerhalb des Repos passiert

Hier steht alles, was **nicht** in der Git-Historie sichtbar ist: Treffen, Tests und Messungen, Einkäufe und Lieferungen, mechanischer Aufbau, Verkabelung, Probleme mit Hardware, Gespräche mit Betreuern, Termine und Präsentationen.

## So legst du einen Eintrag an

1. Neue Wiki-Seite mit dem Namen **`Log-JJJJ-MM-TT-Kurztitel`** anlegen, z. B. `Log-2026-12-18-Fahrtest-MPPI`.
2. Passende Vorlage von [Vorlagen](Vorlagen) hineinkopieren und ausfüllen.
3. Unten in die Tabelle eine Zeile einfügen (**neueste oben**).
4. In der Monatschronik (z. B. [Chronik-2026-12](Chronik-2026-12)) unter dem Datum eine Zeile `- 📓 [Titel](Log-…)` ergänzen. Gibt es für den Tag noch keine Überschrift, eine anlegen (Reihenfolge nach Datum).
5. Wurde dabei etwas entschieden → zusätzlich unter [Entscheidungen](Entscheidungen) eintragen.

Kleinigkeiten ohne eigene Seite (z. B. „Akku geladen, 2 h gefahren“) dürfen direkt als Zeile in die Tabelle, Spalte *Seite* bleibt dann leer.

## Typen

| Typ | Wofür |
|---|---|
| 🗣️ Treffen | Teamtreffen, Betreuergespräch, Absprachen, Aufgabenverteilung |
| 🧪 Test | Fahrtests, Messungen, Kalibrierung (mit Ergebnis und Commit-Stand) |
| 🔧 Aufbau | Mechanik, Verkabelung, Umbau, Montage von Sensoren |
| 🛒 Beschaffung | Bestellungen, Lieferungen, Kosten |
| ⚠️ Problem | Defekte, Ausfälle, Unfälle, Sicherheitsvorfälle |
| 🏁 Meilenstein | Abgaben, Präsentationen, erreichte Meilensteine |
| 📝 Sonstiges | alles andere |

## Einträge

| Datum | Typ | Titel | Wer | Seite |
|---|---|---|---|---|
| 17.12.2026 | 📝 Sonstiges | Loop-Modus (`loop_node`, Branch `LoopingCheckpointsDemo`): Rover fährt Checkpoints endlos ab, in der Simulation getestet, Test am Rover offen → [Navigation-Nav2](Navigation-Nav2#loop-modus) | Alexej Betz | – |
| 17.12.2026 | 🏁 Meilenstein | Web-Demo (`DockerDemoRover/`) für Präsentationen erstellt, in der Simulation getestet → [Web-Demo](Web-Demo) | Alexej Betz | [Web-Demo](Web-Demo) |
| 17.12.2026 | 🔧 Aufbau | Bestätigt: Rahmen (`3dModels/Shoprover/`) gebaut, UWB-Gehäuse (`3dModels/UWB/`) gedruckt und montiert. Rahmen gemessen: 1,00 m × 0,66 m. Genaues Baudatum nachtragen. | Alexej Betz | – |
| 17.12.2026 | 🗣️ Treffen | Entschieden: keine Ultraschallsensoren ([E-09](Entscheidungen)) | Alexej Betz | – |
| 17.12.2026 | 📝 Sonstiges | Wiki angelegt: Struktur, Technik-Seiten, Chronik aus der Git-Historie bis `bca1d33` | Alexej Betz | – |

<!-- Neue Zeilen oben einfügen, Format:
| TT.MM.JJJJ | 🧪 Test | Kurzer Titel | Name | [Log-JJJJ-MM-TT-Titel](Log-JJJJ-MM-TT-Titel) |
-->

## Lücken nachtragen

Für die Zeit vor dem Wiki fehlen Ereignisse außerhalb des Codes. Aus der Historie ergeben sich Fragen, die sich gut als Logbuch-Einträge nachtragen lassen:

- Wann wurde das Hoverboard gekauft, zerlegt und das Fahrgestell aufgebaut? (Task 2)
- Wann wurde die Firmware erstmals erfolgreich geflasht, wann fuhr der Rover zum ersten Mal?
- Wann und wo wurden die Karten `shoprover` (02.12.) und `semcon` (07.12.) aufgenommen?
- Wie lief die Kalibrierung der `anchor_offsets` (ca. 0,8 m und 1,9 m)?
- Was ergaben die Fahrversuche mit RPP, MPPI und Lattice am 15.12.?
- Welche Entscheidung führte weg vom Pi Pico als Motorsteuerung? (siehe [Entscheidungen](Entscheidungen) E-04)
- Wann genau wurden Rahmen und UWB-Gehäuse gebaut, gedruckt und montiert?
- Warum wurde auf die Ultraschallsensoren verzichtet? (Begründung in [Entscheidungen](Entscheidungen) E-09)
