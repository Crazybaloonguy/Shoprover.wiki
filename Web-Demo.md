# Web-Demo (Docker)

Eine Webseite, die live zeigt, **was der Shoprover sieht** (Karte, LiDAR-Punkte, Person mit UWB-Tag) und **was er gerade plant** (globaler Pfad von Nav2, nächste Fahrbewegung, Ziel). Gedacht für Präsentationen: Die Seite läuft auf jedem Gerät mit Browser, z. B. Laptop am Beamer, Tablet oder Handy.

> Code und ausführliche Anleitung: Ordner `DockerDemoRover/` (README.md dort). Entstanden am 17.12.2026, liegt noch **außerhalb** des Shoprover-Repos.

## Zwei Betriebsarten

| Modus | Wofür | Start (im Ordner `DockerDemoRover`) |
|---|---|---|
| **Live** | neben dem echten Rover, auf dem Raspberry Pi oder einem Linux-Rechner im selben WLAN | `docker compose up -d --build` |
| **Simulation** | Demo ohne Hardware: simulierter Supermarkt, eine Person läuft durch die Gänge, der Rover folgt ihr | `docker compose -f docker-compose.sim.yml up -d --build` |

Danach im Browser: `http://<rechner>:8080`.

## Wie es funktioniert

- Im Container läuft der ROS-2-Node **`web_bridge.py`**. Er abonniert die Topics des Rovers (`/map`, `/global_costmap/costmap`, `/scan`, TF, `/plan`, `/local_plan` bzw. `/received_global_plan`, `/goal_update`, `/uwb/tag_pose`, `/uwb/status`, Navigationsstatus), rechnet alles über TF in den Frame `map` um und stellt es per **REST** bereit (`/api/state`, `/api/map.png`, `/api/costmap.png`).
- Die Webseite fragt den Zustand fünfmal pro Sekunde ab und zeichnet ihn. Im Browser ist kein ROS nötig.
- Im Simulationsmodus veröffentlicht **`fake_rover.py`** dieselben Topics wie der echte Rover: Karte, Raycast-LiDAR, Odometrie, TF, Pfade, UWB-Tag. Er nutzt eine eigene `ROS_DOMAIN_ID` (42) und stört deshalb keinen echten Rover.

## Was man sieht

| Farbe | Bedeutung |
|---|---|
| 🔴 Punkte | LiDAR-Messung |
| 🟢 Linie | geplanter Weg (Nav2 `/plan`) |
| 🔵 dicke Linie | nächste Fahrbewegung des Controllers |
| 🟡 Fahne | Ziel (1 m vor der Person) |
| 🟠 Kreis | Person mit UWB-Tag, gestrichelte Linie = Abstand |
| 🟣 nummerierte Kreise | Checkpoints des [Loop-Modus](Navigation-Nav2#loop-modus), der aktuelle gefüllt |
| violett/rot (optional) | Costmap: Hindernisse und Sicherheitszone |

## Hinweise für den Live-Betrieb

- `ROS_DOMAIN_ID` im Container muss gleich wie auf dem Rover sein (Standard 0).
- Der Container nutzt `network_mode: host` und erzwingt UDP für Fast DDS (`FASTDDS_BUILTIN_TRANSPORTS=UDPv4`). Unter Docker Desktop (Windows/macOS) geht nur die Simulation.
- Footprint in der Anzeige: `FOOTPRINT=1.02x0.62` wie in der Nav2-Konfiguration (Rahmen gemessen 1,00 × 0,66 m, siehe [Hardware](Hardware)).
- Noch nicht mit dem echten Rover getestet, nur in der Simulation (17.12.2026). Das Ergebnis des ersten Live-Tests bitte im [Logbuch](Logbuch) eintragen.
