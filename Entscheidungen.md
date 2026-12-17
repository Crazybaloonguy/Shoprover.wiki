# Entscheidungen

Wichtige technische und organisatorische Entscheidungen, jeweils mit **Warum**. So muss niemand später raten, weshalb etwas so gebaut ist.

- Neue Entscheidung: nächste Nummer, Vorlage „Entscheidung“ von [Vorlagen](Vorlagen), **neueste oben**.
- Wird eine Entscheidung geändert: alte nicht löschen, Status auf „ersetzt durch E-xx“ setzen.
- Einträge mit *(rekonstruiert)* wurden nachträglich aus Code und Commits abgeleitet. Bitte vom Team bestätigen oder korrigieren und das Wort dann entfernen.

## Übersicht

| Nr. | Datum | Entscheidung | Status |
|---|---|---|---|
| E-09 | 17.12.2026 | Keine Ultraschallsensoren, nur LiDAR für Hindernisse | ✅ entschieden |
| E-08 | 14.12.2026 | Following Server als Alternative zu `NavigateToPose` (`hybrid`) | ✅ umgesetzt |
| E-07 | 14.12.2026 | Eigener schlanker Nav2-Launch in einem Container | ✅ umgesetzt |
| E-06 | 07.12.2026 | Nav2-Ziel 1 m **vor** den Tag legen | ✅ umgesetzt |
| E-05 | 02.12.2026 | Lokalisierung mit fester Karte + AMCL | ✅ umgesetzt |
| E-04 | Nov. 2026 | Hoverboard direkt vom Raspberry Pi über ros2_control statt über einen Pi Pico | ✅ umgesetzt |
| E-03 | 02.11.2026 | Hoverboard-Firmware *hoverboard-firmware-hack-FOC* (UART) | ✅ umgesetzt |
| E-02 | Okt. 2026 | ROS 2 Jazzy auf Ubuntu 24.04 (Raspberry Pi 4) | ✅ umgesetzt |
| E-01 | Okt. 2026 | UWB (Qorvo DWM3000) für die Personenverfolgung | ✅ umgesetzt |

---


### E-09 – Keine Ultraschallsensoren
- **Datum:** bestätigt 17.12.2026 · **Status:** entschieden
- **Kontext:** Laut Teileliste (31.10.2026) waren 6 Ultraschallsensoren für die toten Winkel hinter den Rädern vorgesehen, die der LiDAR nicht erfasst.
- **Entscheidung:** Es werden keine Ultraschallsensoren verbaut. Hindernisse erkennt allein der RPLIDAR über die Nav2-Costmaps und den Collision Monitor.
- **Warum:** *bitte ergänzen*
- **Folgen:** Tote Winkel direkt am Rover bleiben. Deshalb behält die Recovery in `follow_tag.xml` Hindernisse im 3-m-Quadrat um den Rover. `docs/PartList.md` muss angepasst werden (P-13).

### E-08 – Following Server als Alternative *(rekonstruiert)*
- **Datum:** 14.12.2026 · **Status:** umgesetzt (Standard bleibt `navigate`)
- **Kontext:** Mit `NavigateToPose` plant Nav2 einmal pro Sekunde neu, der Rover folgt verzögert.
- **Entscheidung:** Nav2 Following Server (`opennav_following`) regelt direkt auf 1,7 m Abstand; `hybrid` wechselt bei blockiertem Weg auf den Planer.
- **Folgen:** Following Server hat keine eigene Kollisionsprüfung, der Collision Monitor bremst.
- **Commits:** [`30585a5`](https://github.com/Crazybaloonguy/Shoprover/commit/30585a5), [`fb08e57`](https://github.com/Crazybaloonguy/Shoprover/commit/fb08e57)

### E-07 – Eigener Nav2-Launch *(rekonstruiert)*
- **Datum:** 14.12.2026 · **Status:** umgesetzt
- **Kontext:** `nav2_bringup` startet auch nicht benötigte Server (smoother, route, waypoint_follower, docking); der Raspberry Pi ist knapp an CPU.
- **Entscheidung:** `controller_package/launch/nav2.launch.py` startet nur die benötigten Server, standardmäßig in einem Container.
- **Commit:** [`c4f9d8c`](https://github.com/Crazybaloonguy/Shoprover/commit/c4f9d8c)

### E-06 – Nav-Ziel vor den Tag *(rekonstruiert)*
- **Datum:** 07.12.2026 · **Status:** umgesetzt
- **Kontext:** Der LiDAR sieht die Beine der Person; ein Ziel auf dem Tag liegt in einem Hindernis, die Planung scheitert und die Recovery läuft ständig.
- **Entscheidung:** Ziel `goal_offset` = 1,0 m vor dem Tag auf der Linie Rover → Tag. Die Person bleibt absichtlich ein Hindernis, damit Controller und Collision Monitor vor ihr bremsen.
- **Commit:** [`d76290a`](https://github.com/Crazybaloonguy/Shoprover/commit/d76290a)

### E-05 – Karte + AMCL *(rekonstruiert)*
- **Datum:** 02.12.2026 · **Status:** umgesetzt
- **Entscheidung:** Karte einmal mit SLAM Toolbox aufnehmen, im Betrieb mit `map_server` + AMCL lokalisieren (SLAM in `start.sh` auskommentiert).
- **Commits:** [`b56ab71`](https://github.com/Crazybaloonguy/Shoprover/commit/b56ab71), [`78df449`](https://github.com/Crazybaloonguy/Shoprover/commit/78df449)

### E-04 – Motorsteuerung direkt vom Raspberry Pi *(rekonstruiert)*
- **Datum:** November 2026 · **Status:** umgesetzt
- **Kontext:** Geplant war ein Pi Pico als Motorsteuerung zwischen Raspberry Pi und Motorcontroller (README, `docs/SystemArchitektur.md`, 22.10.).
- **Entscheidung:** Das Hoverboard-Mainboard regelt die Motoren selbst (FOC-Firmware); der Raspberry Pi spricht es per UART über `hoverboard_ros2_control` (diff_drive_controller) an. Ein Pico für den Antrieb entfällt.
- **Warum:** *bitte ergänzen* (vermutlich: weniger Komponenten, fertige ros2_control-Anbindung mit Odometrie für Nav2).
- **Commits:** [`07de996`](https://github.com/Crazybaloonguy/Shoprover/commit/07de996), [`ffb3f9c`](https://github.com/Crazybaloonguy/Shoprover/commit/ffb3f9c)

### E-03 – Hoverboard-Firmware FOC *(rekonstruiert)*
- **Datum:** 02.11.2026 · **Status:** umgesetzt
- **Entscheidung:** Originalfirmware durch [EFeru/hoverboard-firmware-hack-FOC](https://github.com/EFeru/hoverboard-firmware-hack-FOC) ersetzen, Variante `VARIANT_USART`.
- **Commits:** [`8fd0c91`](https://github.com/Crazybaloonguy/Shoprover/commit/8fd0c91), [`b024bd1`](https://github.com/Crazybaloonguy/Shoprover/commit/b024bd1)

### E-02 – ROS 2 Jazzy *(rekonstruiert)*
- **Datum:** Oktober 2026 · **Status:** umgesetzt
- **Entscheidung:** Raspberry Pi 4 mit Ubuntu 24.04.5 LTS und ROS 2 Jazzy.
- **Commit:** [`eb52682`](https://github.com/Crazybaloonguy/Shoprover/commit/eb52682)

### E-01 – UWB für die Personenverfolgung *(rekonstruiert)*
- **Datum:** Oktober 2026 · **Status:** umgesetzt
- **Kontext:** Der Rover muss gezielt *eine* Person verfolgen, auch wenn viele Menschen im Laden sind.
- **Alternativen:** Bluetooth (ungenauer), Kamera (abhängig von Licht und Sicht), GPS (drinnen unbrauchbar).
- **Entscheidung:** UWB mit Qorvo DWM3000EVB: 1 Tag bei der Person, 3 Anker am Rover, Abstand per Laufzeit.
- **Quelle:** [docs/UWB.md](https://github.com/Crazybaloonguy/Shoprover/blob/main/docs/UWB.md)
