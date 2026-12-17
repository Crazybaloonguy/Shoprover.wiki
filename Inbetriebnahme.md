# Inbetriebnahme

Kurzanleitung für den aktuellen Stand. Erstinstallation, Verkabelung und Flashen: [docs/RaspberryPi.md](https://github.com/Crazybaloonguy/Shoprover/blob/main/docs/RaspberryPi.md) und [docs/Build.md](https://github.com/Crazybaloonguy/Shoprover/blob/main/docs/Build.md).

## Einmalig auf dem Raspberry Pi

```bash
git clone --recursive https://github.com/Crazybaloonguy/Shoprover.git ~/Shoprover
cd ~/Shoprover
./install.sh          # ROS-Distro wird erkannt, Submodule, apt, rosdep, colcon build
```

Zusätzlich für UWB: SPI ohne Kernel-Chip-Select (`dtoverlay=spi0-0cs`), Benutzer in die Gruppen für `/dev/spidev0.0` und `/dev/gpiochip0`, Echtzeitpriorität (`@realtime - rtprio 99`). Details: [uwb_package README, Einrichtung](https://github.com/Crazybaloonguy/Shoprover/blob/main/ros2_ws/src/uwb_package/README.md).

## Starten (Reihenfolge)

1. **Räder aufbocken** für den ersten Test, Not-Aus griffbereit.
2. Hoverboard einschalten.
3. Auf dem Pi:
   ```bash
   ./start.sh
   ```
   startet `rplidar_ros`, `hoverboard.launch.py` und Nav2 (`nav2.launch.py` mit `config/nav2_amcl_new.yaml` und `map/semcon.yaml`).
4. Am Laptop in RViz die **Startpose** setzen („2D Pose Estimate“).
5. **UWB-Tag** (Pico) einschalten.
6. Auf dem Pi in einem zweiten Terminal:
   ```bash
   source ros2_ws/install/setup.bash
   ros2 launch uwb_package uwb.launch.py            # oder follow_mode:=hybrid
   ```

**Alternativ statt Schritt 5–6: Loop-Modus.** Der Rover fährt feste Checkpoints immer wieder ab (z. B. für Demos ohne Person). Nicht zusammen mit `uwb.launch.py` starten.
```bash
ros2 launch controller_package loop.launch.py record:=true clear:=true   # in RViz mit "Publish Point" Punkte klicken, dann Strg+C
ros2 launch controller_package loop.launch.py                           # Loop fahren (laps:=3 für 3 Runden)
```
Details: [Navigation (Nav2) → Loop-Modus](Navigation-Nav2#loop-modus).

## Schnellchecks

| Prüfung | Befehl | Erwartung |
|---|---|---|
| LiDAR | `ros2 topic hz /scan` | stetige Rate (RPLIDAR A1: ca. 5–10 Hz) |
| Fahrbefehle | `ros2 topic info /cmd_vel -v` | TwistStamped, Controller als Subscriber |
| UWB-Zustand | `ros2 topic echo /uwb/status` | `ready: …` |
| Ziel an Nav2 | `ros2 topic info /goal_update -v` | Subscriber `bt_navigator` |
| Echtzeit | `ulimit -r` | `99` |

Fehlerbilder und Lösungen: [docs/Build.md, Troubleshooting](https://github.com/Crazybaloonguy/Shoprover/blob/main/docs/Build.md#6-troubleshooting--faq) und [Bekannte Probleme](Bekannte-Probleme).
