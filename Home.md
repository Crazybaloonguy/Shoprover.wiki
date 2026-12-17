# Shoprover Wiki

Der **Shoprover** ist ein autonomer Einkaufsroboter, der einer Person mit einem UWB-Tag folgt, ihre Einkäufe transportiert und dabei Hindernissen per LiDAR ausweicht. Ziel ist, das Einkaufen für Menschen mit Behinderung oder eingeschränkter Mobilität einfacher zu machen.

Code: [Crazybaloonguy/Shoprover](https://github.com/Crazybaloonguy/Shoprover) · Stand des Wikis: abgeglichen bis Commit [`94f5b41`](https://github.com/Crazybaloonguy/Shoprover/commit/94f5b41) (17.12.2026)

---

## Wo finde ich was?

Das Wiki hat drei Bereiche:

| Bereich | Frage, die er beantwortet | Seiten |
|---|---|---|
| **Projekt & Technik** | *Wie ist der Shoprover aufgebaut und wie bringe ich ihn zum Laufen?* | [Projektübersicht](Projektuebersicht) · [Systemarchitektur](Systemarchitektur) · [Hardware](Hardware) · [Antrieb (Hoverboard)](Antrieb-Hoverboard) · [UWB-Personenverfolgung](UWB-Personenverfolgung) · [Navigation (Nav2)](Navigation-Nav2) · [Software & Repository](Software-und-Repository) · [Inbetriebnahme](Inbetriebnahme) · [Web-Demo](Web-Demo) · [Bekannte Probleme](Bekannte-Probleme) |
| **Chronik** | *Was wurde wann im Code gemacht?* (aus der Git-Historie) | [Chronik (Überblick)](Chronik) · [Oktober 2026](Chronik-2026-10) · [November 2026](Chronik-2026-11) · [Dezember 2026](Chronik-2026-12) |
| **Logbuch** | *Was ist außerhalb des Repos passiert?* (Treffen, Tests, Einkäufe, Aufbau, Entscheidungen) | [Logbuch](Logbuch) · [Entscheidungen](Entscheidungen) · [Vorlagen](Vorlagen) |

Wie das Wiki gepflegt wird (neue Commits nachtragen, Logbuch-Einträge anlegen): [Wiki-Pflege](Wiki-Pflege).

---

## Aktueller Stand (Dezember 2026)

- **Antrieb:** Hoverboard mit FOC-Firmware, angesteuert über `hoverboard_ros2_control` (diff_drive_controller) direkt vom Raspberry Pi über UART. Fahren per Controller funktioniert.
- **Lokalisierung:** Karte `semcon` mit SLAM Toolbox erstellt, Nav2 mit AMCL lokalisiert den Rover darin.
- **Personenverfolgung:** 3 UWB-Anker am Rover messen den Abstand zum Tag (Pico 2 W). Position per Least Squares + Hampel- und Kalman-Filter; Ziel geht an Nav2 (`follow_tag.xml`) oder an den Nav2 Following Server (`follow_mode:=hybrid`).
- **In Arbeit:** Tuning des Nav2-Controllers (Regulated Pure Pursuit → Versuche mit MPPI und SmacPlannerLattice, 15.12.2026).

Details und Verlauf: [Chronik](Chronik).

## Team

| Person | GitHub | Schwerpunkt (laut Commits) |
|---|---|---|
| Leonard Schell | `lschell-tech` | UWB (Treiber, Handshake, Ranging, Filter, Following) |
| Marcel Kraft | `mkraft3` | ROS 2, LiDAR, ros2_control, Nav2, Karten |
| Alexej Betz | `Alexej Betz` | Hoverboard-Firmware, Build-Doku, Teileliste |
