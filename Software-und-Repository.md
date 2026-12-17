# Software & Repository

## Aufbau des Repos

| Pfad | Inhalt |
|---|---|
| `README.md` | Projektziele, kritische Funktionen, Aufgaben, Meilensteine |
| `docs/` | Build-Anleitung, Teileliste, Einkaufsliste, Systemarchitektur, UWB-Konzept, Raspberry-Pi-Setup |
| `hoverboard-firmware-hack-FOC/` | Firmware für das Hoverboard-Mainboard → [Antrieb](Antrieb-Hoverboard) |
| `UWB/Driver/pico_pi/` | MicroPython-Treiber + Tag-Programm (`main.py`) für den Pico 2 W |
| `UWB/Driver/raspberry_pi/` | ältere Testprogramme für den Pi (ohne ROS) |
| `ros2_ws/src/` | ROS-2-Workspace (siehe unten) |
| `config/` | Nav2-, SLAM- und Joystick-Parameter → [Navigation](Navigation-Nav2) |
| `map/` | Karten (`semcon`, `shoprover`) |
| `3dModels/` | CAD/STL: Rover-Rahmen (`Shoprover/`), UWB-Gehäuse (`UWB/`) → [Hardware](Hardware#3d-modelle-3dmodels) |
| `install.sh` | Abhängigkeiten installieren, Submodule holen, Workspace bauen |
| `start.sh` | LiDAR, Hoverboard, Nav2 mit AMCL starten |

## ROS-2-Pakete (`ros2_ws/src/`)

| Paket | Sprache | Zweck | Status |
|---|---|---|---|
| `uwb_package` | Python | UWB-Anker, Positionsberechnung, Ziele für Nav2, Following | aktiv entwickelt |
| `hoverboard_ros2_control` (Submodul) | C++ | ros2_control-Treiber, URDF, Bringup | aktiv |
| `controller_package` | Python | `nav2.launch.py` (aktiv genutzt); `controller_node` (erste LiDAR-Hinderniserkennung, Prototyp) | Launch aktiv, Node Prototyp |
| `motor_package` | Python | `hover_serial.py` (serielles Protokoll), `motor_node` | Prototyp, durch ros2_control ersetzt |
| `rplidar_ros` | C++ | LiDAR-Treiber (`/scan`) | aktiv |

## Abhängigkeiten (aus `install.sh`)

ROS 2 Jazzy, `ros-dev-tools`, `navigation2`, `nav2-bringup`, `slam-toolbox`, `xacro`, plus alles aus `rosdep`. Für UWB zusätzlich `python3-spidev`, `python3-lgpio`; für den Following Server `opennav_following`.

## Branches

| Branch | Inhalt |
|---|---|
| `main` | Entwicklungsstand |
| `18-implement-handshake-of-uwb-sensors` | UWB-Handshake (11.11.2026), in `main` übernommen |

Commits laufen überwiegend direkt auf `main`. Merge-Commits vom Typ „Merge branch 'main' of …“ entstehen durch `git pull` ohne Rebase.
