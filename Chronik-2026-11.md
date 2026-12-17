# Chronik November 2026

[← Oktober 2026](Chronik-2026-10) · [Chronik-Überblick](Chronik) · [Dezember 2026 →](Chronik-2026-12)

**Phase:** Treiber für alle Hardware-Teile (UWB, Hoverboard, LiDAR) und erste UWB-Positionsbestimmung. 31 Commits.

Legende: 💻 = Commit im Repo · 📓 = Ereignis außerhalb des Repos (Link ins [Logbuch](Logbuch))

---

### So 01.11.2026
- 💻 [`3d4a8a4`](https://github.com/Crazybaloonguy/Shoprover/commit/3d4a8a4) Leonard Schell – Funktionierender DW3000-Treiber für den Pi Pico (MicroPython, Basis *dwm3000-micropython*).
- 💻 [`daecf65`](https://github.com/Crazybaloonguy/Shoprover/commit/daecf65) Leonard Schell – README für den Pico-Treiber.
- 💻 [`960fd0f`](https://github.com/Crazybaloonguy/Shoprover/commit/960fd0f) Leonard Schell – Beispielprogramme (Geräte-ID, Senden, Empfangen, Ranging). Branch `8-uwb-into-working-state`.

### Mo 02.11.2026
- 💻 [`0568485`](https://github.com/Crazybaloonguy/Shoprover/commit/0568485), [`ac5feab`](https://github.com/Crazybaloonguy/Shoprover/commit/ac5feab) mkraft3 – ROS-2-Paket `controller_package` hochgeladen.
- 💻 [`c7bfb8d`](https://github.com/Crazybaloonguy/Shoprover/commit/c7bfb8d) Alexej Betz – `.gitignore` erweitert (Build-Artefakte der Firmware).
- 💻 [`8fd0c91`](https://github.com/Crazybaloonguy/Shoprover/commit/8fd0c91) Alexej Betz – **Hoverboard-Firmware** `hoverboard-firmware-hack-FOC` ins Repo übernommen.

### Fr 06.11.2026
- 💻 [`dac461a`](https://github.com/Crazybaloonguy/Shoprover/commit/dac461a), [`6eefebc`](https://github.com/Crazybaloonguy/Shoprover/commit/6eefebc) mkraft3 – ROS-Pakete nach `ros2_ws/src` verschoben (Workspace-Struktur).
- 💻 [`07de996`](https://github.com/Crazybaloonguy/Shoprover/commit/07de996) mkraft3 – `hover_serial.py`: Bibliothek für `motor_node`, steuert das Hoverboard per UART.
- 💻 [`98df36a`](https://github.com/Crazybaloonguy/Shoprover/commit/98df36a) mkraft3 – `controller_node` abonniert `/scan` und meldet Hindernisse < 0,5 m im Frontbereich.
- 💻 [`d49962e`](https://github.com/Crazybaloonguy/Shoprover/commit/d49962e) Leonard Schell – **UWB läuft auf dem Raspberry Pi** (Issue 16, PR #17).

### Sa 07.11.2026
- 💻 [`aa2ce17`](https://github.com/Crazybaloonguy/Shoprover/commit/aa2ce17) mkraft3 – `controller_node` bekommt einen `/uwb`-Subscriber (Vorbereitung).

### Mo 09.11.2026
- 💻 [`b024bd1`](https://github.com/Crazybaloonguy/Shoprover/commit/b024bd1) Alexej Betz – Ausführliche **Build-, Flash- und Installationsanleitung** `docs/Build.md`, Firmware auf `VARIANT_USART` konfiguriert.
- 💻 [`5936c11`](https://github.com/Crazybaloonguy/Shoprover/commit/5936c11) Leonard Schell – Erster Versuch: Handshake zwischen Tag und Ankern + ROS-Paket `uwb_package`.
- 💻 [`5fa9a28`](https://github.com/Crazybaloonguy/Shoprover/commit/5fa9a28) Leonard Schell – Ranging nach dem Handshake.

### Mi 11.11.2026
- 💻 [`c8062c8`](https://github.com/Crazybaloonguy/Shoprover/commit/c8062c8) Leonard Schell – **Koordinatenberechnung und Kalman-Filter** (Branch `18-implement-handshake-of-uwb-sensors`).
- 💻 [`f562057`](https://github.com/Crazybaloonguy/Shoprover/commit/f562057) Leonard Schell – Tests (`test_position.py`), `__pycache__` in `.gitignore`.

### So 15.11.2026
- 💻 [`587936b`](https://github.com/Crazybaloonguy/Shoprover/commit/587936b) Marcel Kraft – Flussdiagramm der Hoverboard-Architektur in `Build.md` überarbeitet (ros2_control, SLAM, Nav2).

### Di 17.11.2026
- 💻 [`ffb3f9c`](https://github.com/Crazybaloonguy/Shoprover/commit/ffb3f9c) mkraft3 – **Submodul `hoverboard_ros2_control`** eingebunden.
- 💻 [`d3ee372`](https://github.com/Crazybaloonguy/Shoprover/commit/d3ee372) mkraft3 – `start.sh` und `install.sh`.
- 💻 [`15fc1a7`](https://github.com/Crazybaloonguy/Shoprover/commit/15fc1a7), [`2f97c3f`](https://github.com/Crazybaloonguy/Shoprover/commit/2f97c3f), [`73f124e`](https://github.com/Crazybaloonguy/Shoprover/commit/73f124e), [`26cbcc6`](https://github.com/Crazybaloonguy/Shoprover/commit/26cbcc6), [`871f7b3`](https://github.com/Crazybaloonguy/Shoprover/commit/871f7b3) mkraft3 – Submodul mehrfach aktualisiert (Interface, Xacro, Launch, RViz, Nav2-Konfiguration, STL-Modelle).

### Mi 18.11.2026
- 💻 [`e9d5ca3`](https://github.com/Crazybaloonguy/Shoprover/commit/e9d5ca3) Leonard Schell – UWB-Publisher überarbeitet.
- 💻 [`425afd2`](https://github.com/Crazybaloonguy/Shoprover/commit/425afd2) Leonard Schell – Besseres Logging beim Ranging.

### Di 24.11.2026
- 💻 [`1322179`](https://github.com/Crazybaloonguy/Shoprover/commit/1322179) Leonard Schell – Höhenberechnung und verbesserter Kalman-Filter (Tag und Pi).

### Mi 25.11.2026
- 💻 [`f46b859`](https://github.com/Crazybaloonguy/Shoprover/commit/f46b859) mkraft3 – `start.sh` angepasst.
- 💻 [`b1afa6d`](https://github.com/Crazybaloonguy/Shoprover/commit/b1afa6d) mkraft3 – Submodul aktualisiert (`nav2_amcl.yaml`).
