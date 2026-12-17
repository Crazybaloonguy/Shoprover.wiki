# Navigation (Nav2)

## Überblick

- **Karte:** mit SLAM Toolbox (`online_async`, Parameter `config/mapper_params_online_async.yaml`) aufgenommen, gespeichert unter `map/`.
- **Lokalisierung:** `map_server` + `AMCL`. Die Startpose wird in RViz mit „2D Pose Estimate“ gesetzt.
- **Navigation:** eigener Launch [`controller_package/launch/nav2.launch.py`](https://github.com/Crazybaloonguy/Shoprover/blob/main/ros2_ws/src/controller_package/launch/nav2.launch.py) (seit 14.12.2026). Er startet nur die benötigten Server (controller, planner, behavior, bt_navigator, velocity_smoother, collision_monitor) standardmäßig in **einem Container**, um CPU auf dem Pi zu sparen.
- **Fahrbefehle:** `controller_server` → `cmd_vel_nav` → `velocity_smoother` → `collision_monitor` → `/cmd_vel` → ros2_control.

Gestartet wird alles mit [`start.sh`](https://github.com/Crazybaloonguy/Shoprover/blob/main/start.sh) (siehe [Inbetriebnahme](Inbetriebnahme)).

## Loop-Modus

Branch `LoopingCheckpointsDemo` (17.12.2026, noch nicht in `main`). Der Node `controller_package/loop_node.py` schickt Checkpoints aus [`config/loop_points.yaml`](https://github.com/Crazybaloonguy/Shoprover/blob/LoopingCheckpointsDemo/config/loop_points.yaml) nacheinander als `NavigateToPose` an Nav2. Nach dem letzten Punkt beginnt er wieder beim ersten. Planer, Costmap und Collision Monitor wirken wie beim Folgen. Weil auch der `uwb_node` `NavigateToPose` schickt, darf nur einer von beiden laufen.

| | |
|---|---|
| Punkte setzen | `loop.launch.py record:=true` (mit `clear:=true` neue Liste), in RViz „Publish Point“ klicken, jeder Klick wird gespeichert |
| Fahren | `loop.launch.py` (endlos), `laps:=N`, `start_index:=N`, `points_file:=…` |
| Pro Punkt | `name`, `x`, `y`, optional `yaw` (rad, sonst Blick zum nächsten Punkt) und `wait` (s) |
| Fehler | erneuter Versuch nach `retry_delay` (3 s), nach `max_retries` (2) wird der Punkt übersprungen |
| Beenden | `Strg+C` bricht das laufende Ziel ab, der Rover hält |
| Topics | `/loop/checkpoints` (PoseArray), `/loop/current`, `/loop/status` (alle latched) |

Getestet am 17.12.2026 gegen einen simulierten Nav2-Action-Server (Runden, Wiederholung, Aufzeichnen, Abbruch). **Noch nicht auf dem echten Rover.** Die [Web-Demo](Web-Demo) zeigt die Checkpoints nummeriert auf der Karte.

## Karten

| Karte | Datum | Commit | Auflösung | Verwendung |
|---|---|---|---|---|
| `map/shoprover.yaml` | 02.12.2026 | [`b56ab71`](https://github.com/Crazybaloonguy/Shoprover/commit/b56ab71) | 5 cm | erste Karte |
| `map/semcon.yaml` | 07.12.2026 | [`78df449`](https://github.com/Crazybaloonguy/Shoprover/commit/78df449) | 5 cm | **aktuell in `start.sh`** |

Wo und unter welchen Bedingungen eine Karte aufgenommen wurde, gehört ins [Logbuch](Logbuch).

## Parameterdateien (`config/`)

| Datei | Controller | Planer | Stand |
|---|---|---|---|
| `nav2_amcl_new.yaml` | Regulated Pure Pursuit (0,5 m/s) | SmacPlanner2D | **aktuell in `start.sh`** (seit 14.12.) |
| `nav2_param.yaml` | Regulated Pure Pursuit | SmacPlanner2D | überarbeitet 15.12. |
| `nav2_mppi.yaml` | **MPPI** (`vx_max` 0,5, Footprint-Prüfung) | SmacPlanner2D | Versuch 15.12. („no RPP“) |
| `nav2_lattice.yaml` | MPPI | **SmacPlannerLattice** (diff, 0,5 m Wenderadius) | Versuch 15.12. – für Türen/enge Gänge |
| `old/*.yaml` | – | – | ältere Stände, am 15.12. nach `old/` verschoben |
| `ps4.config.yaml`, `xbox.config.yaml` | – | – | Joystick-Belegung (teleop) |

Alle Dateien nutzen den Footprint 1,02 m × 0,62 m (+ 0,10 m Padding) und `controller_frequency` 10 Hz. Der gemessene Rahmen ist 1,00 m × 0,66 m, also 4 cm breiter als der Footprint (P-12 in [Bekannte Probleme](Bekannte-Probleme)).

## Verlauf

| Datum | Änderung | Commit |
|---|---|---|
| 29.10. | `rplidar_ros` für den RoboPeak-LiDAR hinzugefügt | [`d7cbb71`](https://github.com/Crazybaloonguy/Shoprover/commit/d7cbb71) |
| 06.11. | `controller_node`: einfache Hinderniserkennung (< 0,5 m im ±30°-Bereich) | [`98df36a`](https://github.com/Crazybaloonguy/Shoprover/commit/98df36a) |
| 17.11. | `start.sh`/`install.sh`, SLAM + Nav2 über das Submodul | [`d3ee372`](https://github.com/Crazybaloonguy/Shoprover/commit/d3ee372) |
| 02.12. | Konfigurationen nach `config/` verschoben, erste Karte | [`646a684`](https://github.com/Crazybaloonguy/Shoprover/commit/646a684), [`b56ab71`](https://github.com/Crazybaloonguy/Shoprover/commit/b56ab71) |
| 07.12. | Karte `semcon` | [`78df449`](https://github.com/Crazybaloonguy/Shoprover/commit/78df449) |
| 14.12. | Eigener schlanker Nav2-Launch, neue Konfiguration `nav2_amcl_new.yaml` | [`c4f9d8c`](https://github.com/Crazybaloonguy/Shoprover/commit/c4f9d8c), [`537cf3b`](https://github.com/Crazybaloonguy/Shoprover/commit/537cf3b) |
| 15.12. | Aufräumen (`old/`), Versuche mit MPPI und SmacPlannerLattice | [`70a964a`](https://github.com/Crazybaloonguy/Shoprover/commit/70a964a) … [`bca1d33`](https://github.com/Crazybaloonguy/Shoprover/commit/bca1d33) |

Ergebnisse der Fahrversuche (welcher Controller fährt wie?) bitte als Testprotokoll ins [Logbuch](Logbuch) eintragen und die Wahl unter [Entscheidungen](Entscheidungen) festhalten.
