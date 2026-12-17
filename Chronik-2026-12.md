# Chronik Dezember 2026

[← November 2026](Chronik-2026-11) · [Chronik-Überblick](Chronik)

**Phase:** Integration von UWB-Verfolgung und Nav2, Karten, Tuning. 43 Commits (Stand 17.12.).

Legende: 💻 = Commit im Repo · 📓 = Ereignis außerhalb des Repos (Link ins [Logbuch](Logbuch))

---

### Mi 02.12.2026
- 💻 [`9bba636`](https://github.com/Crazybaloonguy/Shoprover/commit/9bba636) Leonard Schell – UWB: **Interrupts statt Polling** (Pi und Pico).
- 💻 [`a2ba3c8`](https://github.com/Crazybaloonguy/Shoprover/commit/a2ba3c8) Leonard Schell – SPI-Takt auf 1 MHz gesenkt (16 MHz war über die Jumperkabel unzuverlässig), bessere Fehlermeldung bei fehlender Antwort.
- 💻 [`4724b5c`](https://github.com/Crazybaloonguy/Shoprover/commit/4724b5c) Leonard Schell – Hardware-Framefilter (PAN-ID + Ankeradresse), weil Anker 3 nie etwas empfing.
- 💻 [`646a684`](https://github.com/Crazybaloonguy/Shoprover/commit/646a684) mkraft3 – Konfigurationen nach `config/` verschoben, `start.sh` angepasst.
- 💻 [`bcf7346`](https://github.com/Crazybaloonguy/Shoprover/commit/bcf7346) Leonard Schell – `goal_update` wird jetzt korrekt gesetzt und von Nav2 gelesen; Filter optimiert.
- 💻 [`b56ab71`](https://github.com/Crazybaloonguy/Shoprover/commit/b56ab71) mkraft3 – **Erste Karte** `map/shoprover` und Konfiguration hochgeladen.
- 💻 [`92252ab`](https://github.com/Crazybaloonguy/Shoprover/commit/92252ab) Leonard Schell – UWB-Konfiguration für den Prototyp angepasst.

### Fr 04.12.2026
- 💻 [`214a055`](https://github.com/Crazybaloonguy/Shoprover/commit/214a055) Leonard Schell – Behavior Tree **`follow_tag.xml`**.
- 💻 [`5ab4f88`](https://github.com/Crazybaloonguy/Shoprover/commit/5ab4f88) Leonard Schell – Publish-Periode angepasst, Mindestbewegung (`goal_min_move`).
- 💻 [`84c7512`](https://github.com/Crazybaloonguy/Shoprover/commit/84c7512) Leonard Schell – Verhalten beim Pfadfolgen angepasst.
- 💻 [`09575b9`](https://github.com/Crazybaloonguy/Shoprover/commit/09575b9) Leonard Schell – Keine neuen Ziele, solange die Person näher als ca. 1 m ist.

### Mo 07.12.2026
- 💻 [`d76290a`](https://github.com/Crazybaloonguy/Shoprover/commit/d76290a) Leonard Schell – **Nav-Ziel vor den Tag** statt auf den Tag gelegt (Person ist Hindernis in der Costmap).
- 💻 [`78df449`](https://github.com/Crazybaloonguy/Shoprover/commit/78df449) mkraft3 – **Neue Karte** `map/semcon`.
- 💻 [`335c009`](https://github.com/Crazybaloonguy/Shoprover/commit/335c009) Alexej Betz – Firmware: automatisches Abschalten nach Inaktivität deaktiviert, Regelmodus `VLT_MODE` → `SPD_MODE` (*removed timeout hoverboard*). Der UART-Sicherheits-Timeout bleibt aktiv. Siehe [Antrieb](Antrieb-Hoverboard).

### Di 08.12.2026
- 💻 [`cb87ae0`](https://github.com/Crazybaloonguy/Shoprover/commit/cb87ae0) mkraft3 – Submodul aktualisiert (ungenutzte Konfigurationen gelöscht).

### So 13.12.2026
- 💻 [`aa596c0`](https://github.com/Crazybaloonguy/Shoprover/commit/aa596c0) Leonard Schell – **Hampel-Filter** je Anker.

### Mo 14.12.2026
- 💻 [`30585a5`](https://github.com/Crazybaloonguy/Shoprover/commit/30585a5), [`fb08e57`](https://github.com/Crazybaloonguy/Shoprover/commit/fb08e57) Leonard Schell – Nav2 **Following Server** (`follow_mode` `following`/`hybrid`).
- 💻 [`aca139c`](https://github.com/Crazybaloonguy/Shoprover/commit/aca139c) Leonard Schell – UWB-Ranging in eigenen Prozess mit Echtzeitpriorität ausgelagert.
- 💻 [`6e2f7ef`](https://github.com/Crazybaloonguy/Shoprover/commit/6e2f7ef) Leonard Schell – Mehr Debug-Logs.
- 💻 [`537cf3b`](https://github.com/Crazybaloonguy/Shoprover/commit/537cf3b) mkraft3 – Neue Nav2-Konfiguration `nav2_amcl_new.yaml`.
- 💻 [`3524cd4`](https://github.com/Crazybaloonguy/Shoprover/commit/3524cd4) Leonard Schell – uwb_node liest die Odometrie direkt statt über TF (weniger CPU).
- 💻 [`dbb5f33`](https://github.com/Crazybaloonguy/Shoprover/commit/dbb5f33) Leonard Schell – Logging geändert, Fehler korrigiert.
- 💻 [`c4f9d8c`](https://github.com/Crazybaloonguy/Shoprover/commit/c4f9d8c), [`e1d04cc`](https://github.com/Crazybaloonguy/Shoprover/commit/e1d04cc) mkraft3 – **Eigener Nav2-Launch** `controller_package/launch/nav2.launch.py`.
- 💻 [`1ba396d`](https://github.com/Crazybaloonguy/Shoprover/commit/1ba396d) Leonard Schell – Nicht benötigten Interrupt („Frame gesendet“) entfernt.
- 💻 [`29d082f`](https://github.com/Crazybaloonguy/Shoprover/commit/29d082f) mkraft3 – `start.sh` auf neue Nav2-Konfiguration umgestellt.
- 💻 [`87a3f74`](https://github.com/Crazybaloonguy/Shoprover/commit/87a3f74) Leonard Schell – Tag-Höhe geändert (fest 1,70 m über `base_link`).
- 💻 [`36069c6`](https://github.com/Crazybaloonguy/Shoprover/commit/36069c6) Leonard Schell – Launch-Argument `log_level`.
- 💻 [`a5d1d6e`](https://github.com/Crazybaloonguy/Shoprover/commit/a5d1d6e) mkraft3 – Submodul aktualisiert (Publish-Rate, joint_state_broadcaster).
- 💻 [`c9dcbe4`](https://github.com/Crazybaloonguy/Shoprover/commit/c9dcbe4) Leonard Schell – Ankerpositionen geändert (Vorzeichen von y war gespiegelt; Rover drehte sich vom Tag weg).
- 💻 [`b2aa7bc`](https://github.com/Crazybaloonguy/Shoprover/commit/b2aa7bc) Leonard Schell – Position des hinteren Ankers geändert. ⚠️ setzt nebenbei den Submodul-Zeiger zurück ([P-01](Bekannte-Probleme)).

### Di 15.12.2026
- 💻 [`70a964a`](https://github.com/Crazybaloonguy/Shoprover/commit/70a964a) mkraft3 – Nav2-Konfiguration geändert, alte Dateien nach `config/old/`.
- 💻 [`77a07c8`](https://github.com/Crazybaloonguy/Shoprover/commit/77a07c8) mkraft3 – `nav2_param.yaml` aktualisiert.
- 💻 [`c805d83`](https://github.com/Crazybaloonguy/Shoprover/commit/c805d83), [`7af391e`](https://github.com/Crazybaloonguy/Shoprover/commit/7af391e), [`714c776`](https://github.com/Crazybaloonguy/Shoprover/commit/714c776), [`48ded97`](https://github.com/Crazybaloonguy/Shoprover/commit/48ded97) mkraft3 – Versuch **MPPI-Controller** statt Regulated Pure Pursuit (`nav2_mppi.yaml`).
- 💻 [`ef33c7f`](https://github.com/Crazybaloonguy/Shoprover/commit/ef33c7f) mkraft3 – MPPI mit **SmacPlannerLattice** (`nav2_lattice.yaml`).
- 💻 [`bca1d33`](https://github.com/Crazybaloonguy/Shoprover/commit/bca1d33) mkraft3 – MPPI-Parameter angepasst.

### Do 17.12.2026
- 📓 Wiki angelegt (Struktur, Technik-Seiten, Chronik bis `bca1d33`) – siehe [Logbuch](Logbuch).
- 📓 Bestätigt: Rahmen und UWB-Gehäuse gebaut und montiert, Rahmen 1,00 m × 0,66 m – siehe [Logbuch](Logbuch).
- 📓 Entscheidung: keine Ultraschallsensoren – siehe [E-09](Entscheidungen).
- 📓 Loop-Modus (`loop_node`) auf Branch `LoopingCheckpointsDemo` begonnen, noch nicht committet – siehe [Navigation-Nav2](Navigation-Nav2#loop-modus).
- 📓 Web-Demo in Docker erstellt (`DockerDemoRover/`, noch außerhalb des Repos) – siehe [Web-Demo](Web-Demo).
- 💻 [`f1c1c77`](https://github.com/Crazybaloonguy/Shoprover/commit/f1c1c77) Alexej Betz – `docs/Build.md` auf aktuellen Stand gebracht (Regelmodus `SPD_MODE`, Timeouts, Architekturdiagramm, `install.sh`/`start.sh`, 3 UWB-Anker, Pico-Dateiliste, Checkliste, Troubleshooting).
- 💻 [`91a423b`](https://github.com/Crazybaloonguy/Shoprover/commit/91a423b) Alexej Betz – **3D-Modelle** des UWB-Sensorgehäuses (Ober- und Unterteil) und Referenzmodell des UWB-Sensors.
- 💻 [`94f5b41`](https://github.com/Crazybaloonguy/Shoprover/commit/94f5b41) Alexej Betz – **3D-Modell des Rover-Rahmens** (Fusion 360, STL, Bild); UWB-Modelle nach `3dModels/UWB/` verschoben.
