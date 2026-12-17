# UWB-Personenverfolgung

> Ausführlich (alle Parameter, Logausgaben, Einrichtung): [ros2_ws/src/uwb_package/README.md](https://github.com/Crazybaloonguy/Shoprover/blob/main/ros2_ws/src/uwb_package/README.md) · Grundlagen und Alternativen: [docs/UWB.md](https://github.com/Crazybaloonguy/Shoprover/blob/main/docs/UWB.md) · Tag-Seite: [UWB/Driver/pico_pi/README.md](https://github.com/Crazybaloonguy/Shoprover/blob/main/UWB/Driver/pico_pi/README.md)

## Prinzip

Die Person trägt einen **Tag** (Pico 2 W + DWM3000EVB). Am Rover sitzen **3 Anker** (DWM3000EVB direkt am SPI des Raspberry Pi). Jeder Anker misst per Laufzeit (Double-Sided Two-Way Ranging) den Abstand zum Tag. Aus den drei Abständen und den bekannten Ankerpositionen wird die Position der Person berechnet.

## Ablauf

1. **Tag zuerst starten** (`main.py` auf dem Pico). Er wartet auf `ANCHOR_COUNT` (3) Anker.
2. **Handshake:** `uwb_node` registriert jeden Anker beim Tag (ACK, Adressen `0x0001`–`0x0003`, Tag `0x0100`).
3. **Ranging:** Der Tag misst reihum Anker 0, 1, 2 (1 ms Pause). Antwortfenster ca. 15 ms, deshalb läuft das Ranging in einem eigenen Prozess (`ranging_process.py`) mit Echtzeitpriorität `SCHED_FIFO` 80.
4. **Positionsberechnung pro Runde** (10–20 Hz):
   1. `anchor_offsets` addieren (Kalibrierung je Anker)
   2. **Hampel-Filter** je Anker (Median der letzten 7 Werte, ersetzt Ausreißer)
   3. **Least Squares** über alle Distanzen, Tag-Höhe fest 1,70 m; Runde verwerfen, wenn ein Restfehler > 0,25 m
   4. **Kalman-Filter** mit Geschwindigkeitsmodell im Frame `odom`, mit Gate gegen Sprünge
5. **Ausgabe an die Navigation** – je nach `follow_mode`:

| `follow_mode` | Verhalten |
|---|---|
| `navigate` (Standard) | `NavigateToPose` mit Behavior Tree `follow_tag.xml`; neue Ziele über `/goal_update`. Ziel liegt `goal_offset` (1,0 m) **vor** dem Tag, weil die Person selbst in der Costmap ein Hindernis ist. |
| `following` | Nav2 Following Server (`opennav_following`) regelt direkt auf `desired_distance` 1,7 m, ohne Planer. |
| `hybrid` | Following Server, solange die Linie zum Tag frei ist; bei Hindernis, Fehler oder Festhängen Wechsel auf den Planer. |

Start: `ros2 launch uwb_package uwb.launch.py [follow_mode:=hybrid] [log_level:=debug]`

## Aktuelle Parameter (Launch-File, Stand 14.12.2026)

| Parameter | Wert |
|---|---|
| `anchor_addresses` | `[1, 2, 3]` |
| `anchor_positions` | vorne rechts (0,52/−0,255), vorne links (0,52/0,255), hinten rechts (−0,52/−0,18), z = 0 |
| `anchor_offsets` | `[0.104, 0.061, -0.113]` (kalibriert bei ca. 0,8 m und 1,9 m) |
| `publish_period` | 3,0 s |
| `goal_min_move` | 0,5 m |
| `goal_stop_distance` | 1,85 m |
| `goal_offset` | 1,0 m |
| `filter_frame` / `goal_frame` | `odom` / `map` |

## Entwicklungsgeschichte (Kurzfassung)

| Datum | Schritt | Commit |
|---|---|---|
| 20.–22.10. | Konzept und Recherche (docs/UWB.md) | [`e994f04`](https://github.com/Crazybaloonguy/Shoprover/commit/e994f04) |
| 01.11. | Funktionierender MicroPython-Treiber für den Pico (Basis: dwm3000-micropython) | [`3d4a8a4`](https://github.com/Crazybaloonguy/Shoprover/commit/3d4a8a4) |
| 06.11. | UWB läuft auf dem Raspberry Pi (PR #17) | [`d49962e`](https://github.com/Crazybaloonguy/Shoprover/commit/d49962e) |
| 09.11. | Handshake + erstes ROS-Paket, Ranging nach dem Handshake | [`5936c11`](https://github.com/Crazybaloonguy/Shoprover/commit/5936c11), [`5fa9a28`](https://github.com/Crazybaloonguy/Shoprover/commit/5fa9a28) |
| 11.11. | Koordinatenberechnung + Kalman-Filter, Tests | [`c8062c8`](https://github.com/Crazybaloonguy/Shoprover/commit/c8062c8) |
| 24.11. | Höhenberechnung, besserer Kalman | [`1322179`](https://github.com/Crazybaloonguy/Shoprover/commit/1322179) |
| 02.12. | Interrupts statt Polling, Hardware-Framefilter (Anker 3 empfing nichts), `goal_update` funktioniert mit Nav2 | [`9bba636`](https://github.com/Crazybaloonguy/Shoprover/commit/9bba636), [`4724b5c`](https://github.com/Crazybaloonguy/Shoprover/commit/4724b5c), [`bcf7346`](https://github.com/Crazybaloonguy/Shoprover/commit/bcf7346) |
| 04.12. | Behavior Tree `follow_tag.xml`, Mindestbewegung, keine Ziele im 1-m-Bereich | [`214a055`](https://github.com/Crazybaloonguy/Shoprover/commit/214a055) … [`09575b9`](https://github.com/Crazybaloonguy/Shoprover/commit/09575b9) |
| 07.12. | Ziel vor statt auf dem Tag | [`d76290a`](https://github.com/Crazybaloonguy/Shoprover/commit/d76290a) |
| 13.12. | Hampel-Filter je Anker | [`aa596c0`](https://github.com/Crazybaloonguy/Shoprover/commit/aa596c0) |
| 14.12. | Following Server, Ranging in eigenem Prozess, Odometrie statt TF, neue Ankerpositionen | [`30585a5`](https://github.com/Crazybaloonguy/Shoprover/commit/30585a5) … [`b2aa7bc`](https://github.com/Crazybaloonguy/Shoprover/commit/b2aa7bc) |

Vollständig: [Chronik](Chronik).
