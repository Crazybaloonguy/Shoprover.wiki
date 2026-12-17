# Chronik – Überblick

Die Chronik zeigt, **was wann gemacht wurde**. Sie hat zwei Quellen:

- 💻 **Code:** jeder Commit aus [Crazybaloonguy/Shoprover](https://github.com/Crazybaloonguy/Shoprover/commits/main), zusammengefasst pro Tag (ohne Merge-Commits)
- 📓 **Außerhalb des Repos:** Einträge aus dem [Logbuch](Logbuch) (Treffen, Tests, Einkäufe, Aufbau), am selben Tag verlinkt

| Monat | Commits | Schwerpunkt |
|---|---:|---|
| [Oktober 2026](Chronik-2026-10) | 24 | Planung, Doku, Teileliste, LiDAR-Treiber |
| [November 2026](Chronik-2026-11) | 31 | Treiber für UWB, Hoverboard, ROS-2-Workspace, erste UWB-Position |
| [Dezember 2026](Chronik-2026-12) | 43 | Integration UWB + Nav2, Karten, Following Server, Controller-Tuning, 3D-Modelle |

Abgeglichen bis Commit [`94f5b41`](https://github.com/Crazybaloonguy/Shoprover/commit/94f5b41) vom 17.12.2026. Wie neue Commits nachgetragen werden: [Wiki-Pflege](Wiki-Pflege).

## Phasen

```mermaid
gantt
    title Shoprover – Projektphasen (aus der Git-Historie)
    dateFormat  YYYY-MM-DD
    axisFormat  %d.%m.
    section Planung
    Ziele, Architektur, UWB-Konzept, Teileliste :done, p1, 2026-10-12, 2026-10-31
    section Treiber
    LiDAR (rplidar_ros)                         :done, p2a, 2026-10-29, 2026-11-06
    UWB-Treiber Pico + Pi                       :done, p2b, 2026-11-01, 2026-11-09
    Hoverboard-Firmware + Build-Doku            :done, p2c, 2026-11-02, 2026-11-09
    section Lokalisierung & Antrieb
    UWB Handshake, Ranging, Kalman              :done, p3a, 2026-11-09, 2026-11-25
    hoverboard_ros2_control, start/install.sh   :done, p3b, 2026-11-17, 2026-11-25
    section Integration
    UWB → Nav2, Karten, follow_tag.xml          :done, p4, 2026-12-02, 2026-12-08
    Filter, Following Server, Nav2-Tuning       :active, p5, 2026-12-13, 2026-12-15
    section Mechanik & Doku
    Build.md, 3D-Modelle                        :done, p6, 2026-12-17, 1d
```

## Meilensteine im Code

| Datum | Ereignis | Commit |
|---|---|---|
| 12.10.2026 | Repository angelegt | [`c889137`](https://github.com/Crazybaloonguy/Shoprover/commit/c889137) |
| 14.10.2026 | Projektziele und Meilensteine in der README | [`4ebcfc0`](https://github.com/Crazybaloonguy/Shoprover/commit/4ebcfc0) |
| 29.10.2026 | LiDAR-Treiber | [`d7cbb71`](https://github.com/Crazybaloonguy/Shoprover/commit/d7cbb71) |
| 01.11.2026 | UWB-Treiber auf dem Pico funktioniert | [`3d4a8a4`](https://github.com/Crazybaloonguy/Shoprover/commit/3d4a8a4) |
| 02.11.2026 | Hoverboard-Firmware im Repo | [`8fd0c91`](https://github.com/Crazybaloonguy/Shoprover/commit/8fd0c91) |
| 06.11.2026 | UWB auf dem Raspberry Pi (PR #17) | [`d49962e`](https://github.com/Crazybaloonguy/Shoprover/commit/d49962e) |
| 09.11.2026 | Build-Anleitung, UWB-Handshake | [`b024bd1`](https://github.com/Crazybaloonguy/Shoprover/commit/b024bd1), [`5936c11`](https://github.com/Crazybaloonguy/Shoprover/commit/5936c11) |
| 11.11.2026 | UWB-Position mit Kalman-Filter | [`c8062c8`](https://github.com/Crazybaloonguy/Shoprover/commit/c8062c8) |
| 17.11.2026 | ros2_control für das Hoverboard, Start-Skripte | [`ffb3f9c`](https://github.com/Crazybaloonguy/Shoprover/commit/ffb3f9c), [`d3ee372`](https://github.com/Crazybaloonguy/Shoprover/commit/d3ee372) |
| 02.12.2026 | Erste Karte; UWB-Ziele kommen bei Nav2 an | [`b56ab71`](https://github.com/Crazybaloonguy/Shoprover/commit/b56ab71), [`bcf7346`](https://github.com/Crazybaloonguy/Shoprover/commit/bcf7346) |
| 04.12.2026 | Behavior Tree `follow_tag.xml` | [`214a055`](https://github.com/Crazybaloonguy/Shoprover/commit/214a055) |
| 07.12.2026 | Karte `semcon` | [`78df449`](https://github.com/Crazybaloonguy/Shoprover/commit/78df449) |
| 14.12.2026 | Following Server, eigener Nav2-Launch | [`30585a5`](https://github.com/Crazybaloonguy/Shoprover/commit/30585a5), [`c4f9d8c`](https://github.com/Crazybaloonguy/Shoprover/commit/c4f9d8c) |
| 15.12.2026 | Versuche mit MPPI / SmacPlannerLattice | [`c805d83`](https://github.com/Crazybaloonguy/Shoprover/commit/c805d83), [`ef33c7f`](https://github.com/Crazybaloonguy/Shoprover/commit/ef33c7f) |
| 17.12.2026 | Build-Anleitung aktualisiert, 3D-Modelle (Rahmen, UWB-Gehäuse) | [`f1c1c77`](https://github.com/Crazybaloonguy/Shoprover/commit/f1c1c77), [`94f5b41`](https://github.com/Crazybaloonguy/Shoprover/commit/94f5b41) |

## Beiträge

| Person | Commits (ohne Merges) |
|---|---:|
| Marcel Kraft (`mkraft3`) | 49 |
| Leonard Schell (`lschell-tech`) | 38 |
| Alexej Betz | 11 |
