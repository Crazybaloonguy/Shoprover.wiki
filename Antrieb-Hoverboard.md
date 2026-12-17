# Antrieb (Hoverboard)

Der Antrieb besteht aus zwei Ebenen: der **Firmware** auf dem Hoverboard-Mainboard und dem **ROS-2-Treiber** `hoverboard_ros2_control` auf dem Raspberry Pi.

## 1. Firmware (`hoverboard-firmware-hack-FOC/`)

- Basis: [EFeru/hoverboard-firmware-hack-FOC](https://github.com/EFeru/hoverboard-firmware-hack-FOC), ins Repo übernommen am 02.11.2026 ([`8fd0c91`](https://github.com/Crazybaloonguy/Shoprover/commit/8fd0c91)).
- Konfiguration (`Inc/config.h`, Stand 07.12.2026):
  - `VARIANT_USART`, Steuerung über USART2 (Kabel linke Sensorplatine) mit 115200 Baud, `FEEDBACK_SERIAL_USART2` (Telemetrie zurück)
  - `FOC_CTRL` im **`SPD_MODE`** (Drehzahlregelung; bis 07.12. `VLT_MODE`), `I_MOT_MAX = 15` A, `N_MOT_MAX = 1000` rpm
  - `SERIAL_TIMEOUT = 160` (≈ 0,8 s): bleiben UART-Befehle aus, schaltet die Firmware die Motoren ab (Sicherheitsfunktion für CF4)
  - `INACTIVITY_TIMEOUT = 0`: automatisches Abschalten nach 8 min Stillstand deaktiviert (seit 07.12.)
- Protokoll: 8 Byte, Startframe `0xABCD`, `steer` und `speed` je −1000…+1000 (int16), Prüfsumme = `start ^ steer ^ speed` (uint16).

### Änderungen an der Firmware

| Datum | Commit | Änderung |
|---|---|---|
| 02.11.2026 | [`8fd0c91`](https://github.com/Crazybaloonguy/Shoprover/commit/8fd0c91) | Firmware übernommen |
| 09.11.2026 | [`b024bd1`](https://github.com/Crazybaloonguy/Shoprover/commit/b024bd1) | `VARIANT_USART` als Standard in `platformio.ini` |
| 07.12.2026 | [`335c009`](https://github.com/Crazybaloonguy/Shoprover/commit/335c009) | `VLT_MODE` → `SPD_MODE`; Abschalten nach Inaktivität deaktiviert (`INACTIVITY_TIMEOUT 0`, in `main.c` per `#if` abgesichert). Der UART-Timeout bleibt aktiv. |
- Flashen: ST-Link V2 über SWD, ggf. vorher Ausleseschutz entsperren (`make unlock`), dann `pio run -e VARIANT_USART -t upload`.

Anleitung Schritt für Schritt: [docs/Build.md, Abschnitt 2](https://github.com/Crazybaloonguy/Shoprover/blob/main/docs/Build.md#2-hoverboard-firmware-foc).

> ⚠️ Räder beim Flashen und Testen aufbocken. Bei Akkuversorgung den 3,3-V-Pin des ST-Link nicht anschließen.

## 2. ROS-2-Treiber (`hoverboard_ros2_control`, Git-Submodul)

- Submodul unter `ros2_ws/src/hoverboard_ros2_control`, Quelle [mkraft3/hoverboard_ros2_control](https://github.com/mkraft3/hoverboard_ros2_control) (Fork von Robert Gruberskis Projekt). Eingebunden am 17.11.2026 ([`ffb3f9c`](https://github.com/Crazybaloonguy/Shoprover/commit/ffb3f9c)).
- Pakete:
  - `hoverboard_hardware_interface` – ros2_control-Hardware-Interface, spricht das serielle Protokoll der Firmware
  - `hoverboard_demo_description` – URDF/Xacro des Rovers inkl. LiDAR-Link `laser`, STL-Modelle, RViz-Konfigurationen
  - `hoverboard_demo_bringup` – `hoverboard.launch.py` (Controller, robot_state_publisher, Joystick), `hoverboard_controllers.yaml`
- Controller: `diff_drive_controller`, hört auf `/cmd_vel` (TwistStamped), veröffentlicht `/hoverboard_base_controller/odom` und TF `odom → base_link`.
- Wichtige Parameter: `wheel_separation: 0.63`, `wheel_radius: 0.125`, `cmd_vel_timeout: 0.5`.

### Verlauf des Submodul-Stands

Das Hauptrepo zeigt immer auf einen bestimmten Commit des Submoduls. Dieser Zeiger wurde mehrfach geändert:

| Datum | Commit im Hauptrepo | Submodul vorher → nachher | Bemerkung |
|---|---|---|---|
| 17.11. | [`ffb3f9c`](https://github.com/Crazybaloonguy/Shoprover/commit/ffb3f9c) … [`871f7b3`](https://github.com/Crazybaloonguy/Shoprover/commit/871f7b3) | → `d1f69df` | Einbindung, Xacro/Launch angepasst |
| 25.11. | [`b1afa6d`](https://github.com/Crazybaloonguy/Shoprover/commit/b1afa6d) | → `d13a4fa` | `nav2_amcl.yaml` ins Submodul hochgeladen |
| 07.12. | [`335c009`](https://github.com/Crazybaloonguy/Shoprover/commit/335c009) „removed timeout hoverboard“ | `d13a4fa` → `d1f69df` | Eigentliche Änderung war die Firmware (siehe oben); der Submodul-Zeiger ging dabei vermutlich nebenbei auf einen **älteren** Stand |
| 08.12. | [`cb87ae0`](https://github.com/Crazybaloonguy/Shoprover/commit/cb87ae0) | `d1f69df` → `11a170a` | „delete unused config's“ |
| 14.12. | [`a5d1d6e`](https://github.com/Crazybaloonguy/Shoprover/commit/a5d1d6e) | `11a170a` → `25b0478` | Publish-Rate reduziert, joint_state_broadcaster |
| 14.12. | [`b2aa7bc`](https://github.com/Crazybaloonguy/Shoprover/commit/b2aa7bc) „changed position of anchor behind“ | `25b0478` → `11a170a` | **vermutlich versehentlich zurückgesetzt** (UWB-Commit) – siehe [Bekannte Probleme](Bekannte-Probleme) |

Nach `git pull` immer `git submodule update --init --recursive` ausführen (macht `install.sh` automatisch).
