# Systemarchitektur

> Ausführliche Fassung im Repo: [docs/Build.md, Abschnitt 1](https://github.com/Crazybaloonguy/Shoprover/blob/main/docs/Build.md). Die ursprüngliche Planung (mit Pi Pico als Motorsteuerung) steht in [docs/SystemArchitektur.md](https://github.com/Crazybaloonguy/Shoprover/blob/main/docs/SystemArchitektur.md).

## Recheneinheiten

| Einheit | Software | Aufgabe |
|---|---|---|
| **Raspberry Pi 4** (am Rover) | Ubuntu 24.04, ROS 2 Jazzy | LiDAR, UWB-Anker (SPI), Lokalisierung (AMCL), Navigation (Nav2), ros2_control |
| **Hoverboard-Mainboard** (STM32F103) | [hoverboard-firmware-hack-FOC](Antrieb-Hoverboard) (`VARIANT_USART`) | FOC-Regelung der beiden Radmotoren, empfängt Befehle per UART |
| **Raspberry Pi Pico 2 W** (bei der Person) | MicroPython, DW3000-Treiber | UWB-Tag: Handshake mit den Ankern, startet die Abstandsmessungen |
| **Laptop / PC** | RViz | Startpose setzen („2D Pose Estimate“), Karte und Ziele ansehen |

> **Änderung gegenüber der Planung:** Ursprünglich sollte ein zweiter Pi Pico die Motoren ansteuern. Umgesetzt wurde stattdessen die direkte Ansteuerung des Hoverboards vom Raspberry Pi über UART mit `hoverboard_ros2_control`. Siehe [Entscheidungen](Entscheidungen) E-04.

## Datenfluss

```mermaid
flowchart LR
    subgraph Person
        TAG["UWB-Tag<br/>Pico 2 W + DWM3000"]
    end
    subgraph Pi["Raspberry Pi 4 (ROS 2 Jazzy)"]
        UWB["uwb_node<br/>(uwb_package)"]
        LIDAR["rplidar_ros"]
        AMCL["map_server + AMCL"]
        NAV["Nav2<br/>planner / controller /<br/>bt_navigator"]
        FOLLOW["Following Server<br/>(optional)"]
        SMOOTH["velocity_smoother →<br/>collision_monitor"]
        R2C["ros2_control<br/>diff_drive_controller"]
    end
    subgraph HB["Hoverboard"]
        FOC["FOC-Firmware"]
        MOT["2 Radmotoren"]
    end

    TAG -. "UWB (DS-TWR)" .-> UWB
    LIDAR -- "/scan" --> AMCL
    LIDAR -- "/scan" --> NAV
    UWB -- "NavigateToPose + /goal_update" --> NAV
    UWB -- "/uwb/tag_pose" --> FOLLOW
    R2C -- "/hoverboard_base_controller/odom" --> UWB
    AMCL -- "TF map→odom" --> NAV
    NAV -- "cmd_vel_nav" --> SMOOTH
    FOLLOW -- "cmd_vel_nav" --> SMOOTH
    SMOOTH -- "/cmd_vel" --> R2C
    R2C -- "UART 115200" --> FOC --> MOT
```

## Wichtige Topics

| Topic | Von → an | Inhalt |
|---|---|---|
| `/scan` | rplidar_ros → AMCL, Costmaps | LiDAR-Messung |
| `/hoverboard_base_controller/odom` | diff_drive_controller → uwb_node, Nav2 | Odometrie |
| `/uwb/status`, `/uwb/anchors` | uwb_node | Zustand der Anker (transient local) |
| `/uwb/tag_pose` | uwb_node → Following Server | gefilterte Tag-Position in `odom` |
| `/goal_update` | uwb_node → bt_navigator (`GoalUpdater`) | Ziel vor dem Tag in `map` |
| `cmd_vel_nav` → `cmd_vel_smoothed` → `/cmd_vel` | Controller/Following → Smoother → Collision Monitor → ros2_control | Fahrbefehle (TwistStamped) |

## Frames

`map` → `odom` (AMCL) → `base_link` (Odometrie, Mitte der Radachse, ca. 9 cm über dem Boden) → `laser` (URDF).
