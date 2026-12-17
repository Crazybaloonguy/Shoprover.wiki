# Projektübersicht

> Quelle: [README.md im Repo](https://github.com/Crazybaloonguy/Shoprover/blob/main/README.md). Ändern sich Ziele oder Anforderungen, hier und in der README nachziehen und im [Logbuch](Logbuch) bzw. unter [Entscheidungen](Entscheidungen) festhalten, *warum*.

## Ziel

Ein autonomer Einkaufsroboter, der einer zugewiesenen Person beim Einkaufen folgt und ihre Einkäufe transportiert, damit das Einkaufen besonders für Menschen mit Behinderung oder eingeschränkter Mobilität einfacher wird. Der Rover erkennt Hindernisse und bewegt sich sicher in seiner Umgebung.

## Kritische Funktionen

| ID | Funktion | Akzeptanzkriterien | Stand (Dez. 2026) |
|---|---|---|---|
| **CF1** | Autonomes Folgen einer Person | UWB-Tag wird erkannt und verfolgt · Folgeabstand innerhalb Toleranz · Stopp, wenn die Person nicht zuverlässig lokalisiert ist | Umgesetzt mit UWB + Nav2 (`follow_tag.xml`, Following Server). Abstand ca. 1,6–1,7 m ab Rovermitte. Tests laufen. |
| **CF2** | Hinderniserkennung und -vermeidung | Hindernisse im Erfassungsbereich erkannt · Stopp vor dem Hindernis · Weiterfahrt erst bei freiem Weg | Über Nav2 (Costmaps, Collision Monitor) mit RPLIDAR als einzigem Hindernissensor (keine Ultraschallsensoren, [E-09](Entscheidungen)). |
| **CF3** | Autonome Bewegung und Lenkung | Vor, zurück, Stopp, Abbiegen · Befehle vom Raspberry Pi werden ausgeführt · vorhersehbar bei Höchstgeschwindigkeit | Umgesetzt über `hoverboard_ros2_control` (Differentialantrieb), max. 0,5 m/s in Nav2. |
| **CF4** | Ausfallsicherer Betrieb | Kommunikationsverlust → Stillstand · Verlust der Personenverfolgung → Stillstand | Teilweise: UART-Timeout 0,8 s in der Firmware (`SERIAL_TIMEOUT`), `cmd_vel_timeout` 0,5 s im diff_drive_controller, Navigation wird beim Beenden des UWB-Nodes abgebrochen. Siehe [Bekannte Probleme](Bekannte-Probleme). |

Die Spalte „Stand“ ist aus dem Code abgeleitet. Bitte nach Tests aktualisieren und das Testprotokoll im [Logbuch](Logbuch) verlinken.

## Aufgabenpakete

| Task | Inhalt | Hauptsächlich bearbeitet |
|---|---|---|
| 1 | Anforderungen und Systemdesign | Okt. 2026 ([Chronik Oktober](Chronik-2026-10)) |
| 2 | Fahrgestell und mechanischer Aufbau | Rahmen und UWB-Gehäuse gebaut und montiert (3D-Modelle im Repo seit 17.12.2026) → [Hardware](Hardware), [Logbuch](Logbuch) |
| 3 | Stromversorgung und Elektronik | außerhalb des Repos → [Logbuch](Logbuch) |
| 4 | Motorsteuerung | Nov. 2026 (Firmware, ros2_control) |
| 5 | Hinderniserkennung (LiDAR) | ab 29.10.2026, Nav2 ab Dez. 2026 |
| 6 | Personenverfolgung (UWB) | ab 01.11.2026, laufend |
| 7 | Tests und Validierung | laufend → Testprotokolle im [Logbuch](Logbuch) |

## Meilensteine

| # | Meilenstein | Ergebnis laut Plan | Stand (Einschätzung aus dem Repo) |
|---|---|---|---|
| M1 | Planung und Systemdesign abgeschlossen | Anforderungen, Architektur, Teileliste, Schnittstellen festgelegt | ✅ erreicht (Doku Okt. 2026) |
| M2 | Grundsystem und Antrieb funktionsfähig | Fahrgestell aufgebaut, Rover fährt, lenkt und hält sicher an | ✅ weitgehend erreicht (ros2_control, Fahrt per Joystick, Karte aufgenommen Anfang Dez.) |
| M3 | Autonome Navigation und Personenverfolgung integriert | UWB-Verfolgung + LiDAR-Hinderniserkennung + Bewegungsbefehle | 🔄 in Arbeit (Integration 02.–15.12.2026) |
| M4 | Gesamtsystem getestet und dokumentiert | Tests, Einschränkungen, Betriebsanleitung, Doku | ⏳ offen |

Wenn ein Meilenstein erreicht ist: Datum hier eintragen und einen Logbuch-Eintrag (Typ *Meilenstein*) anlegen.
